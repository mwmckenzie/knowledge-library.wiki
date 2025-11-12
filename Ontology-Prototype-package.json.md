# package.json
```json
{
  "name": "ontology-prototype",
  "version": "2.0.0",
  "description": "Hierarchical tagging ontology system for government project governance",
  "type": "module",
  "main": "./dist/ontology.js",
  "types": "./dist/ontology.d.ts",
  "bin": {
    "ontology": "./dist/cli.js"
  },
  "scripts": {
    "build": "tsc",
    "dev": "tsx src/cli.ts",
    "cli": "tsx src/cli.ts",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:once": "vitest run",
    "clean": "rm -rf dist",
    "prepublishOnly": "npm run build"
  },
  "keywords": [
    "ontology",
    "tagging",
    "governance",
    "classification",
    "taxonomy",
    "semantic",
    "hierarchy"
  ],
  "author": "Government Modernization Team",
  "license": "MIT",
  "dependencies": {
    "commander": "^14.0.2",
    "yaml": "^2.4.5"
  },
  "devDependencies": {
    "@types/node": "^22.7.5",
    "@vitest/ui": "^2.1.2",
    "ts-node": "^10.9.2",
    "tsx": "^4.19.1",
    "typescript": "^5.6.3",
    "vitest": "^2.1.2"
  },
  "engines": {
    "node": ">=18.0.0",
    "npm": ">=9.0.0"
  }
}
```