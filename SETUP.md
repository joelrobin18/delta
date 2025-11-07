# Delta Lake - Local Development Setup Guide

This guide will walk you through setting up the Delta Lake project locally and verifying that everything works correctly.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Project Setup](#project-setup)
- [Building the Project](#building-the-project)
- [Running Tests](#running-tests)
- [Verification](#verification)
- [IDE Setup (IntelliJ)](#ide-setup-intellij)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, ensure you have the following installed on your system:

### 1. Java Development Kit (JDK) 11

Delta Lake requires **JDK 11** for building and running.

**Installation:**

- **macOS** (using Homebrew):
  ```bash
  brew install openjdk@11
  ```

- **Ubuntu/Debian**:
  ```bash
  sudo apt update
  sudo apt install openjdk-11-jdk
  ```

- **Windows**: Download from [Oracle](https://www.oracle.com/java/technologies/downloads/#java11) or [AdoptOpenJDK](https://adoptium.net/)

**Verify installation:**
```bash
java -version
```

**Set JAVA_HOME:**
```bash
# macOS
export JAVA_HOME=$(/usr/libexec/java_home -v 11)

# Linux
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64

# Windows (in Command Prompt)
set JAVA_HOME=C:\Program Files\Java\jdk-11
```

Add the export command to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.) to make it permanent.

### 2. Git

**Verify installation:**
```bash
git --version
```

If not installed, visit [git-scm.com](https://git-scm.com/) for installation instructions.

### 3. Python 3.8+ (for Python tests)

**Installation via Conda (Recommended):**

Download and install [Anaconda](https://www.anaconda.com/download/) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html).

**Verify installation:**
```bash
python3 --version
conda --version
```

### 4. SBT (Scala Build Tool)

SBT is included in the project under `build/sbt`, so **no separate installation is required**. The project uses a bundled SBT launcher.

---

## Project Setup

### 1. Clone the Repository

```bash
git clone https://github.com/delta-io/delta.git
cd delta
```

Or if you're already in a cloned repository:
```bash
cd /path/to/delta
```

### 2. Configure Memory for SBT (Optional but Recommended)

The project includes a `.sbtopts` file with recommended settings. The default is `-J-Xmx4G` (4GB of heap memory).

If you have limited memory, you can modify `.sbtopts`:
```bash
# Edit .sbtopts
echo "-J-Xmx2G" > .sbtopts
```

---

## Building the Project

### 1. Compile the Project

```bash
build/sbt compile
```

This command will:
- Download all required dependencies
- Compile all Scala/Java source files
- Generate necessary files (e.g., parsers)

**Expected time**: 5-15 minutes (depending on your system and internet speed)

### 2. Package Artifacts

To create JAR files:

```bash
build/sbt package
```

This generates JAR files for all modules in their respective `target/` directories.

### 3. Build Specific Modules

To build only specific components:

```bash
# Build only the Spark module
build/sbt spark/compile

# Build only the Kernel module
build/sbt kernel/compile

# Build only connectors
build/sbt connectors/compile
```

---

## Running Tests

### Scala/Java Tests

#### Run All Tests

```bash
# Using the test script (recommended)
./run-tests.py

# Or using SBT directly
build/sbt test
```

#### Run Tests by Project Group

```bash
# Run only Spark tests
./run-tests.py --group spark

# Run only Kernel tests
./run-tests.py --group kernel

# Run only Iceberg compatibility tests
./run-tests.py --group iceberg

# Run only Spark Python tests
./run-tests.py --group spark-python
```

#### Run Specific Test Suites

```bash
# Run a specific test suite
build/sbt 'spark/testOnly org.apache.spark.sql.delta.DeltaLogSuite'

# Run a specific test within a suite
build/sbt 'spark/testOnly *.DeltaLogSuite -- -z "test name"'
```

#### Run with Coverage

```bash
./run-tests.py --coverage
```

### Python Tests

#### 1. Setup Python Environment

Create a Conda environment from the provided configuration:

```bash
# Create environment (use absolute path)
conda env create --name delta_python_tests --file=$(pwd)/python/environment.yml

# Activate the environment
conda activate delta_python_tests
```

#### 2. Run Python Tests

```bash
# Make sure the environment is activated
conda activate delta_python_tests

# Run all Python tests
python3 python/run-tests.py
```

### Integration Tests

```bash
# Run integration tests
./run-integration-tests.py
```

---

## Verification

Follow these steps to verify your setup is working correctly:

### 1. Verify Compilation

```bash
build/sbt compile
```

**Expected output**: Should complete with `[success]` message.

### 2. Run a Quick Test

Run a simple, fast test suite to verify everything works:

```bash
build/sbt 'spark/testOnly org.apache.spark.sql.delta.DeltaLogSuite'
```

**Expected output**: Tests should pass with output similar to:
```
[info] DeltaLogSuite:
[info] - checkpoint
[info] - snapshot
[info] Run completed in X seconds.
[info] Total number of tests run: XX
[info] Suites: completed X, aborted 0
[info] Tests: succeeded XX, failed 0, canceled 0, ignored 0, pending 0
[info] All tests passed.
```

### 3. Verify Python Setup (if applicable)

```bash
conda activate delta_python_tests
python3 -c "import pyspark; print('PySpark version:', pyspark.__version__)"
```

**Expected output**: Should print the PySpark version without errors.

### 4. Build and Test a Complete Module

```bash
# Clean, compile, package, and test the spark module
build/sbt spark/clean spark/compile spark/package spark/test
```

---

## IDE Setup (IntelliJ)

IntelliJ IDEA is the recommended IDE for Delta Lake development.

### Import Project

1. **Clone** the repository (if you haven't already)
   ```bash
   git clone https://github.com/delta-io/delta.git ~/delta
   ```

2. **Open IntelliJ** and select:
   - `File` → `New` → `Project from Existing Sources...`
   - Navigate to `~/delta`

3. **Import as SBT project**:
   - Select `Import project from external model` → `sbt`
   - Click `Next`

4. **Configure Project**:
   - Set `Project JDK` to Java 11
   - Enable `Use SBT shell for: project reload` and `builds`
   - Click `Finish`

5. **Generate Sources** (Important):
   ```bash
   # In your terminal
   build/sbt clean compile package
   ```

   This generates parser files and other sources needed for IntelliJ to properly index the project.

### Verify IntelliJ Setup

1. Wait for IntelliJ to finish indexing
2. Search for `DeltaLogSuite` (press `Cmd+O` / `Ctrl+N`)
3. Open the file
4. Right-click on the class name → `Run 'DeltaLogSuite'`

If tests run successfully, your IDE is properly configured!

### Troubleshooting IntelliJ

If you see parser-related errors like:
```
Error: object DeltaSqlBaseParser is not a member of package io.delta.sql.parser
```

**Solution**:
1. Ensure you're using Java 11:
   ```bash
   export JAVA_HOME=$(/usr/libexec/java_home -v 11)
   ```

2. Compile via SBT CLI:
   ```bash
   build/sbt clean compile
   ```

3. In IntelliJ:
   - Go to `File` → `Project Structure` → `Modules` → `delta-spark`
   - Remove any `target` folders under `Source Folders`
   - Click `Apply`

4. Rebuild and re-run your test

---

## Troubleshooting

### Common Issues

#### 1. Java Version Mismatch

**Error**: `Unsupported class file major version XX`

**Solution**: Ensure you're using Java 11:
```bash
java -version  # Should show version 11.x.x
export JAVA_HOME=$(/usr/libexec/java_home -v 11)  # macOS
# or
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64  # Linux
```

#### 2. Out of Memory Errors

**Error**: `java.lang.OutOfMemoryError: Java heap space`

**Solution**: Increase SBT memory in `.sbtopts`:
```bash
echo "-J-Xmx8G" > .sbtopts
```

#### 3. SBT Download Issues

**Error**: Dependency download failures

**Solution**: Clean and retry:
```bash
build/sbt clean cleanFiles
rm -rf ~/.ivy2/cache
build/sbt compile
```

#### 4. Python Environment Issues

**Error**: `No module named 'pyspark'`

**Solution**: Recreate the Conda environment:
```bash
conda env remove --name delta_python_tests
conda env create --name delta_python_tests --file=$(pwd)/python/environment.yml
conda activate delta_python_tests
```

#### 5. Tests Failing Locally

**Solution**: Ensure you're on a clean state:
```bash
# Clean everything
build/sbt clean

# Recompile
build/sbt compile

# Run specific failing test
build/sbt 'spark/testOnly *.YourTestSuite'
```

---

## Quick Reference Commands

```bash
# Compile everything
build/sbt compile

# Run all tests
./run-tests.py

# Run Spark tests only
./run-tests.py --group spark

# Run specific test suite
build/sbt 'spark/testOnly *.DeltaLogSuite'

# Package JARs
build/sbt package

# Clean build artifacts
build/sbt clean

# Python tests
conda activate delta_python_tests
python3 python/run-tests.py

# Check code style
build/sbt scalastyle
```

---

## Next Steps

- Read the [CONTRIBUTING.md](CONTRIBUTING.md) guide for development guidelines
- Check the [README.md](README.md) for project overview and documentation links
- Visit [Delta Lake Documentation](https://docs.delta.io) for usage examples
- Join the [Delta Lake Community Slack](https://go.delta.io/slack)

---

## Additional Resources

- **Official Documentation**: https://docs.delta.io
- **API Documentation**: https://docs.delta.io/latest/delta-apidoc.html
- **GitHub Issues**: https://github.com/delta-io/delta/issues
- **Community Slack**: https://go.delta.io/slack
- **Mailing List**: https://groups.google.com/forum/#!forum/delta-users

---

**Happy Coding!** If you encounter any issues not covered in this guide, please check existing GitHub issues or create a new one.
