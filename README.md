# Hono Server with TypeScript

A simple Hono server built with Bun and TypeScript that provides an endpoint to execute functions with string input.

## Features

- 🚀 Built with Hono framework
- 📦 Uses Bun runtime
- 🔧 TypeScript support
- 🎯 Single endpoint for function execution
- 📊 Execution time tracking
- 🔍 Multiple example functions

## Installation

Make sure you have [Bun](https://bun.sh) installed, then install dependencies:

```bash
pnpm install
```

## Usage

### Start the server

```bash
# Development mode with hot reload
pnpm dev

# Production mode
pnpm start
```

The server will start on `http://localhost:3000` by default.

### API Endpoints

#### 1. Health Check
```http
GET /
```

Returns server status and available functions.

#### 2. Execute Function
```http
POST /execute
Content-Type: application/json

{
  "input": "Hello World",
  "functionName": "toUpperCase"
}
```

**Request Body:**
- `input` (required): The string to process
- `functionName` (optional): The function to execute (defaults to "default")

**Response:**
```json
{
  "success": true,
  "result": "HELLO WORLD",
  "executionTime": 1
}
```

#### 3. Get Available Functions
```http
GET /functions
```

Returns list of available functions.

### Available Functions

- `toUpperCase`: Convert string to uppercase
- `toLowerCase`: Convert string to lowercase
- `reverse`: Reverse the string
- `countChars`: Count characters and frequency
- `addExcitement`: Add exclamation marks
- `removeVowels`: Remove all vowels
- `countWords`: Count and list words
- `default`: Return input with metadata

### Example Usage

#### Using curl:

```bash
# Execute toUpperCase function
curl -X POST http://localhost:3000/execute \
  -H "Content-Type: application/json" \
  -d '{"input": "hello world", "functionName": "toUpperCase"}'

# Execute default function
curl -X POST http://localhost:3000/execute \
  -H "Content-Type: application/json" \
  -d '{"input": "test string"}'

# Get available functions
curl http://localhost:3000/functions
```

#### Using JavaScript/TypeScript:

```typescript
// Execute a function
const response = await fetch('http://localhost:3000/execute', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    input: 'Hello World',
    functionName: 'reverse'
  })
});

const result = await response.json();
console.log(result.result); // "dlroW olleH"
```

## Development

### Scripts

- `pnpm dev`: Start development server with hot reload
- `pnpm start`: Start production server
- `pnpm build`: Build the project
- `pnpm type-check`: Run TypeScript type checking

### Project Structure

```
src/
├── index.ts      # Main server file
├── types.ts      # TypeScript type definitions
└── functions.ts  # Example functions
```

## Environment Variables

- `PORT`: Server port (default: 3000)

## Notes

- No CORS restrictions are applied as requested
- The server runs on both Bun and Node.js environments
- All functions are synchronous for simplicity
- Error handling is included for invalid function names
