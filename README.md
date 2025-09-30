MULTI_STAGE_DOCKER_FILE----It’s a Dockerfile where you use multiple FROM statements in the same file. Each stage builds on the previous stage.
Early stages → used for building, compiling, installing dependencies.
Final stage → clean, lightweight, only keeps what’s needed to run.
This way, you don’t ship unnecessary build tools or caches into production.

Why multi-stage builds?
Smaller image size → fewer MBs = faster to build, ship, and run.
Efficiency → only keeps what’s required to run the app, not the build tools.
Security → avoids leaving compilers, build dependencies, and other stuff inside the production image.

How it works?
In a Dockerfile, you can have multiple FROM instructions.
Stage 1 (Builder Stage): Use a heavy image (e.g., python:3.10) with all dependencies and tools. Build or install everything here.
Stage 2 (Final Stage): Use a lighter base image (e.g., python:3.10-slim or alpine) and copy only what is needed (app code, built files, requirements) from Stage 1.
That way, the final container runs only the essentials, while all the bulky build steps remain in the first stage and don’t carry over.

Typical multi-stage Python Dockerfile:

# Stage 1 - Build
FROM python:3.10 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --prefix=/install -r requirements.txt
COPY . .

# Stage 2 - Run
FROM python:3.10-slim
WORKDIR /app
COPY --from=builder /install /usr/local
COPY . .
CMD ["python", "script.py"]


Here’s how you “know” what to copy:
Instead of copying all of /usr/local/lib/python3.x/site-packages (which may be huge), you pip install into a separate folder (/install) → and copy just that.
Copy only your app code (.py files) needed to run.
