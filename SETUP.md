# Delta Lake - Complete Setup Guide

This comprehensive guide provides step-by-step instructions for setting up the complete Delta Lake development environment. Delta Lake is an open-source storage framework that enables building Lakehouse architectures with various compute engines.

## Table of Contents

- [Prerequisites](#prerequisites)
- [System Requirements](#system-requirements)
- [Quick Start](#quick-start)
- [Detailed Setup Instructions](#detailed-setup-instructions)
  - [1. Install Java Development Kit](#1-install-java-development-kit)
  - [2. Install Scala Build Tool (SBT)](#2-install-scala-build-tool-sbt)
  - [3. Clone the Repository](#3-clone-the-repository)
  - [4. Python Environment Setup](#4-python-environment-setup)
  - [5. Build the Project](#5-build-the-project)
- [IDE Setup](#ide-setup)
  - [IntelliJ IDEA Setup](#intellij-idea-setup)
- [Building Components](#building-components)
- [Running Tests](#running-tests)
- [Docker Setup](#docker-setup)
- [Troubleshooting](#troubleshooting)
- [Additional Resources](#additional-resources)

---

## Prerequisites

Before setting up Delta Lake, ensure you have the following installed:

- **Operating System**: Linux, macOS, or Windows (with WSL2 recommended)
- **Git**: Version 2.x or higher
- **Internet Connection**: Required for downloading dependencies

## System Requirements

- **Minimum RAM**: 8 GB (16 GB recommended)
- **Disk Space**: At least 10 GB free space
- **CPU**: Multi-core processor (4+ cores recommended)

---

## Quick Start

For experienced developers who want to get started quickly:

```bash
# 1. Install Java 11
# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install openjdk-11-jdk

# On macOS
brew install openjdk@11

# 2. Clone the repository
git clone https://github.com/delta-io/delta.git
cd delta

# 3. Build the project
build/sbt compile

# 4. Run tests
build/sbt test
```

---

## Detailed Setup Instructions

### 1. Install Java Development Kit

Delta Lake requires **Java 11** or higher. Java 17 is required for building against Spark master.

#### On Ubuntu/Debian:

```bash
sudo apt-get update
sudo apt-get install openjdk-11-jdk
```

#### On macOS:

```bash
# Using Homebrew
brew install openjdk@11

# Add to PATH
echo 'export PATH="/usr/local/opt/openjdk@11/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

#### On Windows:

1. Download the JDK from [AdoptOpenJDK](https://adoptopenjdk.net/) or [Oracle](https://www.oracle.com/java/technologies/downloads/)
2. Run the installer
3. Set `JAVA_HOME` environment variable

#### Verify Installation:

```bash
java -version
# Should show: openjdk version "11.x.x" or higher

echo $JAVA_HOME
# Should show the path to your Java installation
```

#### Set JAVA_HOME (if not set):

**Linux/macOS:**
```bash
# Add to ~/.bashrc or ~/.zshrc
export JAVA_HOME=$(/usr/libexec/java_home -v 11)  # macOS
# OR
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64  # Linux

# Reload shell configuration
source ~/.bashrc  # or source ~/.zshrc
```

**Windows:**
```cmd
setx JAVA_HOME "C:\Program Files\Java\jdk-11"
```

### 2. Install Scala Build Tool (SBT)

Delta Lake uses SBT version **1.9.9** for building the project. The repository includes a bundled SBT launcher script, so you don't need to install SBT separately.

#### Verify SBT:

```bash
cd delta
./build/sbt sbtVersion
# Should show: [info] 1.9.9
```

#### (Optional) Install SBT globally:

**On Ubuntu/Debian:**
```bash
echo "deb https://repo.scala-sbt.org/scalasbt/debian all main" | sudo tee /etc/apt/sources.list.d/sbt.list
curl -sL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x2EE0EA64E40A89B84B2DF73499E82A75642AC823" | sudo apt-key add
sudo apt-get update
sudo apt-get install sbt
```

**On macOS:**
```bash
brew install sbt
```

### 3. Clone the Repository

```bash
# Clone the Delta Lake repository
git clone https://github.com/delta-io/delta.git

# Navigate to the project directory
cd delta

# (Optional) Checkout a specific branch or tag
git checkout v3.3.0  # Replace with desired version
```

### 4. Python Environment Setup

Delta Lake includes Python APIs. To develop and test Python components, you need to set up a Python environment.

#### Prerequisites:

- **Python 3.8+** (Python 3.8.18 recommended)
- **Conda** (Anaconda or Miniconda)

#### Install Conda:

**On Linux/macOS:**
```bash
# Download Miniconda installer
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

# Run the installer
bash Miniconda3-latest-Linux-x86_64.sh

# Follow the prompts and restart your terminal
```

**On macOS (alternative):**
```bash
brew install --cask miniconda
```

**On Windows:**
Download and install from [Anaconda.com](https://www.anaconda.com/download/)

#### Create Python Environment:

```bash
# Navigate to the delta repository
cd delta

# Create conda environment from the provided file
# Use absolute path (replace <absolute_path_to_delta_repo> with actual path)
conda env create --name delta_python_tests --file=$PWD/python/environment.yml

# Activate the environment
conda activate delta_python_tests

# Verify installation
python --version
# Should show: Python 3.8.18
```

### 5. Build the Project

#### Initial Build:

```bash
# Navigate to the project root
cd delta

# Compile all modules
build/sbt compile
```

This will:
- Download all required dependencies
- Compile Scala, Java, and Python code
- Generate necessary source files
- Build all submodules

**Note:** The initial build may take 10-30 minutes depending on your system and internet speed.

#### Build Specific Modules:

```bash
# Build only the core spark module
build/sbt spark/compile

# Build kernel modules
build/sbt kernelApi/compile
build/sbt kernelDefaults/compile

# Build connectors
build/sbt standalone/compile
build/sbt iceberg/compile
```

#### Generate JAR Artifacts:

```bash
# Generate all JARs
build/sbt package

# Generate a specific module's JAR
build/sbt spark/package
```

#### Build with Different Spark Versions:

```bash
# Build with Spark 3.5.7 (default)
build/sbt compile

# Build with Spark master (4.0.2-SNAPSHOT)
build/sbt -DsparkVersion=master compile
```

---

## IDE Setup

### IntelliJ IDEA Setup

IntelliJ IDEA is the recommended IDE for Delta Lake development.

#### Step 1: Install IntelliJ IDEA

Download and install [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download/) (free) or Ultimate Edition.

#### Step 2: Install Required Plugins

1. Open IntelliJ IDEA
2. Go to **File** → **Settings** → **Plugins**
3. Install the following plugins:
   - **Scala** (essential)
   - **SBT** (essential)
   - **Python** (for Python development)

#### Step 3: Import Project

1. Open IntelliJ IDEA
2. Select **File** → **New** → **Project from Existing Sources...**
3. Navigate to your `delta` directory and select it
4. Choose **Import project from external model** → **sbt**
5. Click **Next**
6. Configure the following settings:
   - **Project JDK**: Select Java 11
   - **Use SBT shell**: Check "for imports" and "for builds"
7. Click **Finish**
8. Wait for IntelliJ to index the project (this may take several minutes)

#### Step 4: Initial Build in Terminal

**Important:** Before opening the project in IntelliJ, run an initial build in the terminal:

```bash
cd delta
build/sbt clean compile package
```

This generates necessary files for IntelliJ to properly index the repository.

#### Step 5: Verify Setup

1. In IntelliJ, navigate to **src/test/scala/org/apache/spark/sql/delta/DeltaLogSuite**
2. Right-click on the class name
3. Select **Run 'DeltaLogSuite'**
4. The test should compile and run successfully

---

## Building Components

### Core Delta Spark

```bash
# Compile
build/sbt spark/compile

# Package JAR
build/sbt spark/package

# Run tests
build/sbt spark/test
```

### Delta Kernel

Delta Kernel is a pure Java library for reading and writing Delta tables.

```bash
# Build Kernel API
build/sbt kernelApi/compile
build/sbt kernelApi/package

# Build Kernel Defaults
build/sbt kernelDefaults/compile
build/sbt kernelDefaults/package

# Run Kernel tests
build/sbt kernelApi/test
build/sbt kernelDefaults/test
```

### Connectors

#### Delta Standalone Connector

```bash
# Build
build/sbt standalone/compile

# Generate shaded JAR
build/sbt standalone/assembly

# Test
build/sbt standalone/test
```

#### Delta Iceberg Connector

```bash
# Build
build/sbt iceberg/compile

# Package
build/sbt iceberg/package

# Test
build/sbt testDeltaIcebergJar/test
```

#### Delta Hudi Connector

```bash
# Build
build/sbt hudi/compile

# Package
build/sbt hudi/package
```

### Storage Modules

```bash
# Build storage
build/sbt storage/compile

# Build S3 DynamoDB storage
build/sbt storageS3DynamoDB/compile
```

---

## Running Tests

### Scala/Java Tests

#### Run All Tests:

```bash
build/sbt test
```

#### Run Tests for Specific Module:

```bash
# Test spark module
build/sbt spark/test

# Test kernel module
build/sbt kernelApi/test
```

#### Run Specific Test Suite:

```bash
build/sbt 'spark/testOnly org.apache.spark.sql.delta.optimize.OptimizeCompactionSQLSuite'
```

#### Run Single Test:

```bash
build/sbt 'spark/testOnly *.OptimizeCompactionSQLSuite -- -z "optimize command: on partitioned table - all partitions"'
```

### Python Tests

#### Setup:

```bash
# Activate Python environment
conda activate delta_python_tests

# Set JAVA_HOME (if not already set)
export JAVA_HOME=$(/usr/libexec/java_home -v 11)  # macOS
# OR
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64  # Linux
```

#### Run Python Tests:

```bash
# Run all Python tests
python3 run-tests.py

# Run tests from the python directory
python3 python/run-tests.py

# Run specific test file
python3 python/run-tests.py --test delta.tests.test_deltatable
```

### Integration Tests

```bash
# Run integration tests
python3 run-integration-tests.py
```

---

## Docker Setup

Delta Lake provides a Dockerfile for containerized development and testing.

### Build Docker Image:

```bash
# Build the image
docker build -t delta-lake:latest .

# This will create an Ubuntu-based image with:
# - OpenJDK 8
# - Python 3.8
# - PySpark 3.5.3
# - All required Python dependencies
```

### Run Tests in Docker:

```bash
# Run container interactively
docker run -it --rm -v $(pwd):/delta delta-lake:latest bash

# Inside the container
cd /delta
build/sbt test
```

---

## Troubleshooting

### Common Issues

#### Issue 1: "object DeltaSqlBaseParser is not a member of package io.delta.sql.parser"

**Solution:**
```bash
# Ensure you're using Java 11
export JAVA_HOME=$(/usr/libexec/java_home -v 11)

# Clean and recompile
build/sbt clean compile

# In IntelliJ: File → Project Structure → Modules → delta-spark
# Remove any target folders under "Source Folders"
```

#### Issue 2: Out of Memory Errors

**Solution:**
```bash
# Increase SBT memory (already configured in .sbtopts)
# The project is configured with -J-Xmx4G

# For additional memory, create/edit .sbtopts:
echo "-J-Xmx8G" >> .sbtopts
```

#### Issue 3: Python Tests Fail - ImportError

**Solution:**
```bash
# Rebuild the project
build/sbt clean package

# Reinstall Python package
conda activate delta_python_tests
cd python
pip install -e .
```

#### Issue 4: SBT Download Errors

**Solution:**
```bash
# Clear SBT cache
rm -rf ~/.sbt/boot
rm -rf ~/.ivy2/cache

# Retry build
build/sbt compile
```

#### Issue 5: Test Timeouts

**Solution:**
```bash
# Tests are configured with appropriate timeouts
# If you still experience timeouts, run tests with:
build/sbt "testOnly * -- -l org.scalatest.tags.Slow"
```

### Getting Help

If you encounter issues not covered here:

1. **Check Existing Issues**: [GitHub Issues](https://github.com/delta-io/delta/issues)
2. **Community Slack**: [Join Delta Users Slack](https://go.delta.io/slack)
3. **Mailing List**: [delta-users Google Group](https://groups.google.com/forum/#!forum/delta-users)
4. **Documentation**: [Official Delta Lake Docs](https://docs.delta.io)

---

## Additional Resources

### Documentation

- **Official Documentation**: https://docs.delta.io
- **API Documentation**:
  - [Scala API](https://docs.delta.io/latest/delta-apidoc.html)
  - [Java API](https://docs.delta.io/latest/api/java/index.html)
  - [Python API](https://docs.delta.io/latest/api/python/index.html)
- **Quick Start Guide**: https://docs.delta.io/latest/quick-start.html
- **Protocol Specification**: See [PROTOCOL.md](PROTOCOL.md) in the repository

### Contributing

- **Contributing Guide**: See [CONTRIBUTING.md](CONTRIBUTING.md)
- **Code of Conduct**: See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

### Build Configurations

#### Environment Variables

```bash
# Spark Version Selection
export sparkVersion=3.5.7     # Use specific Spark version
export sparkVersion=master    # Use Spark master branch

# Java Version
export JAVA_HOME=/path/to/java-11

# SBT Options (configured in .sbtopts)
# -J-Xmx4G  # Maximum heap size
```

#### SBT Commands Reference

```bash
# Compilation
build/sbt compile              # Compile all modules
build/sbt spark/compile        # Compile specific module

# Testing
build/sbt test                 # Run all tests
build/sbt spark/test          # Run tests for specific module
build/sbt testOnly <class>    # Run specific test class

# Packaging
build/sbt package             # Create JARs for all modules
build/sbt spark/package       # Create JAR for specific module
build/sbt assembly            # Create fat JARs (for applicable modules)

# Cleaning
build/sbt clean               # Clean all build artifacts
build/sbt spark/clean         # Clean specific module

# Code Style
build/sbt scalafmtAll         # Format all Scala code
build/sbt javafmtAll          # Format all Java code
build/sbt scalastyle          # Check Scala style

# Multiple Commands
build/sbt clean compile test  # Chain multiple commands
```

### Module Structure

Delta Lake is organized into multiple modules:

- **spark**: Core Delta Spark implementation
- **kernel-api**: Java API for reading/writing Delta tables
- **kernel-defaults**: Default implementations for Kernel
- **storage**: Abstract storage layer
- **storage-s3-dynamodb**: S3 with DynamoDB log store
- **standalone**: Standalone connector for non-Spark engines
- **iceberg**: Apache Iceberg compatibility
- **hudi**: Apache Hudi compatibility
- **sharing**: Delta Sharing integration
- **contribs**: Community contributions

### Performance Tips

1. **Parallel Builds**: SBT is configured to build modules in parallel
2. **Incremental Compilation**: SBT only recompiles changed files
3. **Test Parallelization**: Configure with `parallelExecution := true`
4. **Memory**: Increase JVM memory if needed (edit `.sbtopts`)

### Debugging

#### Enable Debug Logging:

```bash
# SBT debug mode
build/sbt --debug compile

# Test debug mode
build/sbt "testOnly * -- -oF"
```

#### Remote Debugging Tests:

```bash
# Run tests with remote debugging enabled
build/sbt -jvm-debug 5005 test

# In IntelliJ: Run → Edit Configurations → Add Remote JVM Debug
# Set port to 5005 and start debugging
```

---

## Verification Checklist

After completing the setup, verify everything works:

- [ ] Java 11+ is installed and `JAVA_HOME` is set
- [ ] Can run `build/sbt sbtVersion` successfully
- [ ] Can run `build/sbt compile` without errors
- [ ] Can run `build/sbt spark/test` (at least one test passes)
- [ ] Python environment is set up (if developing Python APIs)
- [ ] IntelliJ can import and build the project
- [ ] Can run a test from IntelliJ

---

## Next Steps

After setting up your development environment:

1. **Explore Examples**: Check the `examples/` directory for sample code
2. **Read the Protocol**: Review [PROTOCOL.md](PROTOCOL.md) to understand Delta Lake internals
3. **Run Benchmarks**: Explore the `benchmarks/` directory
4. **Contribute**: Review [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines
5. **Join the Community**: Connect with other developers on [Slack](https://go.delta.io/slack)

---

## Summary

You now have a complete Delta Lake development environment set up. The key points are:

1. **Java 11+** is required
2. **SBT** is used for building (bundled in `build/sbt`)
3. **Python 3.8+** with Conda for Python development
4. **IntelliJ IDEA** is recommended for IDE
5. Use `build/sbt compile` to build and `build/sbt test` to test

For questions or issues, please refer to the [Delta Lake documentation](https://docs.delta.io) or reach out to the community on [Slack](https://go.delta.io/slack).

Happy coding with Delta Lake!
