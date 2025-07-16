# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Java Physical Name Generator (java-pname) - a multi-module Spring Boot application that converts logical names to physical names in various case formats (UPPER_SNAKE, lower_snake, UpperCamel, lowerCamel, UPPER-KEBAB, lower-kebab).

## Project Structure

- **pname-common**: Core library containing the main processing logic
- **pname-cmd**: Command-line interface application
- **pname-web**: Web interface with React/TypeScript frontend
- **pname-batch**: Batch processing module

## Development Commands

### Java/Gradle Commands
```bash
# Build all modules
./gradlew build

# Run tests
./gradlew test

# Run web application
./gradlew :pname-web:bootRun

# Run command-line application
./gradlew :pname-cmd:bootRun

# Clean build artifacts
./gradlew clean
```

### Frontend Commands (pname-web)
```bash
cd pname-web

# Build frontend assets
npm run build

# Lint TypeScript/React code
npm run lint

# Clean frontend build artifacts
npm run clean
```

## Architecture

### Core Components

1. **Tokenizer** (`cherry.pname.tokenizer`): Breaks down logical names into tokens
2. **Dictionary** (`cherry.pname.dict`): Loads and manages word dictionaries from TSV/CSV files
3. **Processor** (`cherry.pname.processor`): Main processing engine that converts logical names to physical names
4. **Case Forms** (`cherry.pname.caseform`): Handles different case format conversions

### Key Interfaces

- `Processor`: Main processing interface with `process(String pname)` method
- `Tokenizer`: Tokenizes input text into manageable tokens
- `DictLoader`: Loads dictionary data from various sources (files, resources, streams)

### Web Layer

- `PnameController`: REST API endpoints for name generation
- React frontend with Material-UI components
- Vite-based build system outputting to `src/main/resources/static/javascript`

## Configuration

- Java 21 is required
- Spring Boot 3.5.3
- Uses Gradle multi-project structure
- Frontend uses React 19 with TypeScript and Vite
- Dictionary files are in TSV format

## Testing

Tests use JUnit 5 Platform with Spring Boot Test framework. Key test classes:
- `CaseFormImplTest`: Tests case conversion logic
- `DictLoaderImplTest`: Tests dictionary loading
- `TokenizerImplTest`: Tests tokenization logic

## Key Files

- `dict.tsv`: Dictionary file containing word mappings
- `build.gradle`: Root Gradle configuration
- `pname-web/vite.config.ts`: Frontend build configuration
- `pname-web/package.json`: Frontend dependencies and scripts