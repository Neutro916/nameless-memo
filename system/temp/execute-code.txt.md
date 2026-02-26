---
description: Execute code API route template
limit: 20000
---

import type { NextApiRequest, NextApiResponse } from 'next';
import { exec } from 'child_process';
import path from 'path';
import fs from 'fs';

interface ExecuteResponse {
  stdout: string;
  stderr: string;
  exitCode: number;
  executionTime: number;
}

interface ErrorResponse {
  error: string;
}

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse<ExecuteResponse | ErrorResponse>
) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  const { projectPath, filePath, language } = req.body;

  if (!projectPath || !filePath || !language) {
    return res.status(400).json({ error: 'Project path, file path, and language are required' });
  }

  // Security: Validate paths
  const normalizedProjectPath = path.normalize(projectPath);
  const normalizedFilePath = path.normalize(filePath);
  
  if (!normalizedProjectPath.startsWith('C:\\') && !normalizedProjectPath.startsWith('/')) {
    return res.status(403).json({ error: 'Invalid project path' });
  }

  const fullPath = path.join(normalizedProjectPath, normalizedFilePath);
  if (!fullPath.startsWith(normalizedProjectPath)) {
    return res.status(403).json({ error: 'File path traversal detected' });
  }

  if (!fs.existsSync(fullPath)) {
    return res.status(404).json({ error: 'File not found' });
  }

  // Timeout for execution (10 seconds)
  const TIMEOUT = 10000;
  const startTime = Date.now();

  try {
    let command: string;

    switch (language.toLowerCase()) {
      case 'javascript':
      case 'js':
        command = `node "${fullPath}"`;
        break;
      case 'python':
      case 'py':
        command = `python "${fullPath}"`;
        break;
      case 'java':
        const className = path.basename(filePath, '.java');
        const dir = path.dirname(fullPath);
        command = `cd "${dir}" && javac "${fullPath}" && java -cp "${dir}" ${className}`;
        break;
      case 'typescript':
      case 'ts':
        command = `npx ts-node "${fullPath}"`;
        break;
      default:
        return res.status(400).json({ error: `Unsupported language: ${language}` });
    }

    exec(command, { timeout: TIMEOUT }, (error, stdout, stderr) => {
      const executionTime = Date.now() - startTime;
      
      res.status(200).json({
        stdout: stdout.toString(),
        stderr: stderr.toString(),
        exitCode: error ? (error.code || 1) : 0,
        executionTime
      });
    });

  } catch (error) {
    res.status(500).json({ error: 'Failed to execute file' });
  }
}
