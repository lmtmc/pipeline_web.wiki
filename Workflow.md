# 🔄 Workflow - LMT Pipeline Web

## Overview

This guide walks you through the complete workflow for using LMT Pipeline Web, from initial login to job completion. Follow these steps to effectively manage your LMT pipeline projects.

## 📋 Table of Contents

1. [Authentication & Login](#authentication--login)
2. [Project Selection](#project-selection)
3. [Session Management](#session-management)
4. [Runfile Operations](#runfile-operations)
5. [Job Submission](#job-submission)
6. [Job Monitoring](#job-monitoring)
7. [Results Management](#results-management)
8. [Troubleshooting](#troubleshooting)

## 🔐 Authentication & Login

### Step 1: Access the Application

1. Open your web browser
2. Navigate to the LMT Pipeline Web URL
3. You'll see the login page

### Step 2: Login Process

1. **Enter Project ID (PID)**: Use your assigned Project ID (e.g., `2023-S1-US-17`)
2. **Enter Password**: Use your project-specific password
3. **Optional**: Check "Remember Me" for persistent login
4. **Click Login**: Submit your credentials

### Step 3: Authentication Verification

- ✅ **Success**: You'll be redirected to the main dashboard
- ❌ **Failure**: Check your PID and password, try again

**Common Issues:**
- Invalid PID format
- Expired password
- Network connectivity issues

## 📁 Project Selection

### Step 1: View Available Projects

After login, you'll see:
- **Admin Users**: Admin dashboard with user management
- **Regular Users**: Individual project interface

### Step 2: Select Your Project

1. **Browse Projects**: View list of available projects
2. **Search**: Use search functionality to find specific projects
3. **Select**: Click on your project to access it

### Step 3: Project Access

- **Project Dashboard**: Overview of project status
- **Session List**: Available sessions for the project

## 📂 Session Management

### Understanding Sessions

Sessions are isolated workspaces for different processing configurations:
- **Default Session**: `session-0` (base configuration)
- **Custom Sessions**: User-created sessions for specific workflows

### Step 1: View Current Sessions

1. Navigate to the Sessions section
2. View available sessions for your project
3. Check session status and contents

### Step 2: Create New Session

1. **Click "Clone Session"**
2. **Enter Session Name**: Use descriptive names (e.g., `session-1-calibration`)
3. **Confirm Creation**: Session will be created with base configuration

### Step 3: Switch Between Sessions

1. **Select Session**: Click on desired session
2. **Load Configuration**: Session data will be loaded
3. **Verify Contents**: Check runfiles

### Step 4: Delete Sessions

1. **Select Session**: Choose session to delete
2. **Confirm Deletion**: Verify you want to remove the session
3. **Cleanup**: Session and all associated files will be removed

## 📄 Runfile Operations

### Understanding Runfiles

Runfiles contain configuration parameters for pipeline processing:
- **Observation Parameters**: Source, frequency, integration time
- **Processing Settings**: Calibration, flagging, imaging parameters
- **Output Configuration**: File formats, naming conventions

### Step 1: View Available Runfiles

1. **Select Session**: Choose the session containing your runfiles
2. **Browse Runfiles**: View list of available runfiles

### Step 2: View Runfile Contents

1. **Select Runfile**: Click on a runfile name

### Step 3: Edit Runfile

1. **Open Editor**: Click "Edit" on the runfile after select one or multiple rows
2. **Modify Parameters**: Change values as needed
3. **Validate Changes**: Check for syntax errors (under develop)
4. **Save Changes**: Confirm modifications

### Step 4: Clone Runfile

1. **Select Source**: Choose runfile to clone
2. **Create Copy**: Generate new runfile with different name
3. **Modify Copy**: Edit the cloned runfile as needed

### Step 5: Delete Runfile

1. **Select Runfile**: Choose file to delete
2. **Confirm Deletion**: Verify removal
3. **Cleanup**: File will be permanently removed

## 🚀 Job Submission

### Step 1: Prepare for Submission

1. **Select Runfile**: Choose the runfile to process
2. **Verify Parameters**: Double-check all settings
3. **Check Dependencies**: Ensure required files are available

### Step 2: Submit Job

1. **Click "Submit Job"**
2. **Enter Email**: Provide email for notifications
3. **Review Settings**: Confirm job parameters
4. **Submit**: Start the job processing

### Step 3: Job Confirmation

- ✅ **Success**: Job ID assigned, processing started
- ❌ **Failure**: Check error messages and retry

**Job Information:**
- **Job ID**: Unique identifier for tracking
- **Submission Time**: When job was submitted
- **Estimated Duration**: Expected processing time (under develop)
- **Status**: Current job state

## 📊 Job Monitoring

### Step 1: Track Job Status

1. **Check Status**: Monitor current job state from current runfile

### Job Status Types

- **🔄 Queued**: Job waiting in queue
- **⚡ Running**: Job currently processing
- **✅ Completed**: Job finished successfully
- **❌ Failed**: Job encountered errors
- **⏸️ Paused**: Job temporarily stopped

### Step 2: Monitor Progress

1. **Real-time Updates**: Status updates every 30 seconds

### Step 3: Handle Job Issues (Need to access to unity server not from the interface)

**If Job Fails:**
1. **Check Logs**: Review error messages
2. **Identify Issue**: Determine cause of failure
3. **Fix Parameters**: Correct configuration if needed
4. **Resubmit**: Submit corrected job

**If Job is Slow:**
1. **Check Queue**: See if other jobs are running
2. **Monitor Resources**: Check server load
3. **Wait or Cancel**: Decide to wait or cancel job

## 📁 Results Management

### Step 1: Access Results

1. **View Results**: Access TAPS URL

## 🛠️ Troubleshooting

### Common Issues and Solutions

#### Login Problems

**Issue**: Cannot log in with valid credentials
**Solutions**:
- Check PID format (e.g., `2023-S1-US-17`)
- Verify password is correct
- Clear browser cache and cookies
- Contact administrator if issues persist

#### Job Submission Failures

**Issue**: Job fails to submit
**Solutions**:
- Check runfile syntax
- Verify all required parameters
- Ensure sufficient disk space
- Check SSH connectivity

#### Job Processing Errors

**Issue**: Job fails during processing
**Solutions**:
- Review job logs for error messages
- Check input data quality
- Verify parameter values
- Contact support for complex issues

#### Performance Issues

**Issue**: Slow response times
**Solutions**:
- Check server load
- Reduce concurrent jobs
- Optimize runfile parameters
- Monitor system resources

### Getting Help

1. **Check Documentation**: Review this guide and API reference
2. **Review Logs**: Check application and job logs
3. **Contact Support**: Email lmt-support@umass.edu
4. **Report Issues**: Use GitHub issue tracker

## 📈 Best Practices

### General Guidelines

1. **Use Descriptive Names**: Name sessions and runfiles clearly
2. **Test Small First**: Start with small datasets
3. **Keep Backups**: Save important configurations
4. **Document Changes**: Record parameter modifications
5. **Monitor Resources**: Watch system usage

### Session Management

1. **Organize by Purpose**: Create sessions for different workflows
2. **Clone Before Modifying**: Always clone before major changes
3. **Clean Up Regularly**: Remove unused sessions
4. **Version Control**: Keep track of session versions

### Job Submission

1. **Verify Parameters**: Double-check all settings
2. **Use Appropriate Email**: Provide valid email for notifications
3. **Monitor Progress**: Check job status regularly
4. **Handle Failures**: Learn from failed jobs

### Data Management

1. **Organize Files**: Use consistent naming conventions
2. **Validate Inputs**: Check data quality before processing
3. **Archive Results**: Save important outputs
4. **Document Process**: Record processing steps

---

**Next Steps**: Check out the [API Reference](./api-reference.md) for technical details or the [Examples](./examples/) for practical usage scenarios.