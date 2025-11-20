# CLAUDE.md - AI Assistant Guide for docker-searchsploit

## Project Overview

**docker-searchsploit** is a Docker containerization of `searchsploit`, the command-line search tool for Offensive Security's Exploit Database. This project provides a lightweight, portable way to run searchsploit without installing dependencies on the host system.

### Purpose
- Provide isolated, containerized access to the Exploit Database
- Enable quick exploit searching in any environment with Docker
- Maintain a minimal footprint using Alpine Linux as the base image

### Maintainer
BELARBI SAMY - https://github.com/0x539-Samy

---

## Repository Structure

```
docker-searchsploit/
├── .git/                 # Git repository metadata
├── Dockerfile           # Container build instructions (441 bytes)
├── README              # Project documentation (currently empty)
└── docker-compose.yml  # Docker Compose configuration (currently empty)
```

### File Descriptions

#### Dockerfile (Primary Component)
- **Base Image**: `alpine` - Minimal Linux distribution
- **Dependencies Installed**:
  - `bash` - Shell interpreter
  - `curl` - HTTP client
  - `ca-certificates` - SSL/TLS certificates
  - `openssh-client` - SSH client tools
  - `git` - Version control (used to clone exploit-database)
  - `ncurses-libs` - Terminal handling libraries
- **Repository Cloned**: `offensive-security/exploit-database` from GitHub
- **Symlink**: Creates `/usr/bin/searchsploit` pointing to the cloned tool
- **Working Directory**: `/app/exploit-database`
- **Entry Point**: `/usr/bin/searchsploit` - Container runs searchsploit by default

#### README
Currently empty - needs content about usage and setup

#### docker-compose.yml
Currently empty - needs service definition for orchestration

---

## Development Workflows

### Initial Setup
```bash
# Clone the repository
git clone <repository-url>
cd docker-searchsploit

# Build the Docker image
docker build -t docker-searchsploit .

# Run searchsploit
docker run --rm docker-searchsploit <search-term>
```

### Making Changes

1. **Always work on feature branches** following the pattern: `claude/claude-md-<session-id>`
2. **Test Docker builds** after any Dockerfile modifications
3. **Verify searchsploit functionality** before committing
4. **Keep the image minimal** - only add necessary dependencies

### Git Workflow

#### Current Branch
- Development: `claude/claude-md-mi6qath0xjnt33db-01R48REy4E6hiNFhvhL9kPGq`
- Always push to branch-specific names starting with `claude/`

#### Commit Conventions
- Use clear, descriptive commit messages
- Follow pattern: `<type>: <description>`
  - `init:` - Initial setup/creation
  - `feat:` - New features
  - `fix:` - Bug fixes
  - `docs:` - Documentation changes
  - `refactor:` - Code restructuring
  - `chore:` - Maintenance tasks

#### Push Protocol
```bash
# Always use -u flag for first push
git push -u origin <branch-name>

# Retry logic: If network failures occur, retry up to 4 times
# with exponential backoff (2s, 4s, 8s, 16s)
```

---

## Key Conventions for AI Assistants

### Docker Best Practices

1. **Image Size Optimization**
   - Use Alpine Linux (already implemented)
   - Chain RUN commands to reduce layers
   - Clean package manager cache (`rm -Rf /var/cache/apk/*`)
   - Avoid installing unnecessary packages

2. **Security Considerations**
   - Keep base image updated
   - Use specific package versions when possible
   - Don't run as root (consider adding USER directive)
   - Scan for vulnerabilities regularly

3. **Maintainability**
   - Document each RUN command's purpose
   - Use LABEL instructions for metadata
   - Keep Dockerfile readable with proper spacing
   - Use multi-stage builds if build dependencies are needed

### File Modification Guidelines

#### When Modifying Dockerfile
- **Test the build**: Always run `docker build` after changes
- **Verify functionality**: Run the container and test searchsploit
- **Check image size**: Use `docker images` to monitor size changes
- **Document changes**: Update comments explaining modifications

#### When Updating README
- Include:
  - Purpose and features
  - Installation instructions
  - Usage examples
  - Build instructions
  - Contributing guidelines
  - License information

#### When Configuring docker-compose.yml
- Define service name (e.g., `searchsploit`)
- Set appropriate image name
- Consider volume mounts for:
  - Custom wordlists
  - Results/output directory
  - Database updates
- Add useful aliases or command shortcuts
- Document environment variables

### Code Quality Standards

1. **Dockerfile Linting**
   - Follow Dockerfile best practices
   - Use hadolint for static analysis
   - Avoid `latest` tags in production

2. **Documentation**
   - Keep CLAUDE.md updated with structural changes
   - Document all environment variables
   - Provide usage examples for common scenarios

3. **Testing Checklist**
   - [ ] Docker image builds successfully
   - [ ] Container runs without errors
   - [ ] searchsploit command works
   - [ ] Database is accessible and current
   - [ ] Image size is reasonable (<500MB preferred)

---

## Dependencies and Technologies

### Runtime Dependencies (in Container)
- **Alpine Linux**: Minimal base OS (~5MB)
- **Bash**: Shell for script execution
- **Git**: Clones and updates exploit-database
- **curl**: HTTP operations
- **OpenSSH Client**: SSH operations
- **ncurses-libs**: Terminal UI support
- **ca-certificates**: SSL/TLS verification

### External Dependencies
- **Exploit Database**: https://github.com/offensive-security/exploit-database
  - Cloned at build time
  - Contains searchsploit tool and exploit archives
  - Updated independently from container

### Build Tools Required
- Docker Engine (v20.10+ recommended)
- Docker Compose (v2.0+ recommended, if using compose)

---

## Common Tasks for AI Assistants

### 1. Completing the docker-compose.yml
```yaml
version: '3.8'

services:
  searchsploit:
    build: .
    image: docker-searchsploit:latest
    container_name: searchsploit
    volumes:
      - exploit-db:/app/exploit-database
    # Override entrypoint for interactive use
    # entrypoint: ["/bin/bash"]
    stdin_open: true
    tty: true

volumes:
  exploit-db:
```

### 2. Completing the README
Should include:
- Project description
- Prerequisites (Docker)
- Build instructions
- Usage examples
- Updating the database
- Contributing guidelines

### 3. Adding Database Update Capability
Consider adding a script or instruction to update the exploit database:
```bash
git -C /app/exploit-database pull
```

### 4. Optimization Ideas
- Add `.dockerignore` file
- Implement multi-stage builds if needed
- Add healthcheck directive
- Create shell aliases for common searches
- Add volume for persistent database storage

---

## Security Context

This project packages a **security testing tool** (searchsploit) used for:
- Authorized penetration testing
- Security research
- CVE/exploit verification
- Defensive security analysis
- CTF challenges

**Important**: This tool should only be used in authorized contexts:
- Professional penetration testing engagements
- Bug bounty programs
- Security research with proper authorization
- Educational/training environments
- CTF competitions

AI assistants should:
- Support legitimate security research and testing
- Refuse requests for malicious use
- Encourage responsible disclosure
- Promote defensive security practices

---

## Improvement Roadmap

### High Priority
- [ ] Complete README with usage documentation
- [ ] Complete docker-compose.yml with service definition
- [ ] Add .dockerignore file
- [ ] Add database update mechanism

### Medium Priority
- [ ] Add version tags for releases
- [ ] Implement automated builds (CI/CD)
- [ ] Add healthcheck to Dockerfile
- [ ] Create shell wrapper scripts for common tasks
- [ ] Add vulnerability scanning to build process

### Low Priority
- [ ] Multi-architecture support (ARM, x86_64)
- [ ] Reduce image size further
- [ ] Add custom wordlist support
- [ ] Create Kubernetes manifests
- [ ] Add metrics/logging

---

## Troubleshooting Guide

### Build Failures
- **Issue**: `apk add` fails
  - **Solution**: Update Alpine package index, check network connectivity

- **Issue**: Git clone fails
  - **Solution**: Check GitHub availability, verify network access

### Runtime Issues
- **Issue**: searchsploit command not found
  - **Solution**: Verify symlink creation in Dockerfile:10

- **Issue**: Database is outdated
  - **Solution**: Rebuild image or implement update mechanism

### Size Issues
- **Issue**: Image too large
  - **Solution**: Review installed packages, ensure cache cleanup

---

## Resources

### Official Documentation
- **Exploit Database**: https://www.exploit-db.com/
- **searchsploit**: https://www.exploit-db.com/searchsploit
- **Alpine Linux**: https://alpinelinux.org/
- **Docker**: https://docs.docker.com/

### Related Projects
- offensive-security/exploit-database (upstream)
- Various searchsploit Docker implementations

---

## Change Log

### Recent Commits
- `baff79a` - init docker-compose file
- `b6f16f1` - init docker-compose file
- `5d0dd84` - init: add Dockerfile

---

## Notes for AI Assistants

### When Approaching This Repository:

1. **Understand the Context**: This is a security tool for authorized testing
2. **Preserve Simplicity**: Keep the minimal Alpine-based design
3. **Test Changes**: Always verify Docker builds work
4. **Document Everything**: Update this file with structural changes
5. **Security First**: Consider security implications of changes
6. **Follow Git Protocol**: Use correct branch naming and push procedures

### Questions to Ask Before Making Changes:

- Does this change increase image size significantly?
- Is this package/dependency necessary?
- Will this work in a containerized environment?
- Does this maintain compatibility with searchsploit?
- Is the change properly documented?

### Red Flags to Avoid:

- Adding unnecessary dependencies
- Ignoring Docker best practices
- Skipping build testing
- Pushing to wrong branches
- Making security-reducing changes
- Increasing attack surface

---

**Last Updated**: 2025-11-20
**Version**: 1.0
**Status**: Active Development
