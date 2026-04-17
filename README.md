# Module 10 CI/CD Practical Task

## Goal
Run Jenkins using Docker, create and build a Freestyle project, and explore basic Jenkins functionality.

## Setup
I ran Jenkins locally using Docker Compose with a persistent Docker volume:

- Jenkins UI: http://localhost:8080
- Persistent volume: `jenkins_home`

## Steps completed
1. Started Jenkins in Docker
2. Retrieved initial admin password from the container
3. Installed suggested plugins
4. Created Freestyle jobs
5. Ran successful and failed builds
6. Restarted Jenkins and verified persistence

## Jobs created
### hello-freestyle
Prints:
- greeting
- current date
- current user
- current directory

### success-and-fail
Used `exit 1` to simulate a failed build.

### greet-user
Parameterized build with `NAME` string parameter.

## What I learned
- Jenkins automates build steps
- Build status depends on command exit codes
- Console Output is essential for debugging
- Persistent storage is necessary so Jenkins configuration survives container restarts