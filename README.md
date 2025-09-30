A repository demonstrating that moon 1.40.5 makes `uv` recreate the virtual environment when ruuning a docker image created with moon tooling.

The `moon` workspace has just a single `api` Python project containing [a basic FastAPI webserver](https://fastapi.tiangolo.com/#example) using `uv` to handle the dependencies.

## Bug summary

Running the `moon r api:dev` (which launches the web API on the system directly) command does not reinstall the project dependencies (as expected).

However, running the Docker container with a `moon` task (`CMD ["moon", "run", "api:run-in-docker"]`) makes `uv` recreate the virtual environment and reinstall the dependencies, which defeats the purpose of a Docker image (which should not add source/dependency code at runtime) and extends the container launch time.

## Docker image creation with moon tooling

### Create the Dockerfile

The following command

```sh
$ moon docker file api Dockerfile.api
✔ Docker image? debian:bookworm-slim
✔ Build task? (none)
✔ Start task? run-in-docker
```

Modifications:
- installation of curl and git to respectively install moon and uv:

```Dockerfile
# - curl is necessary to download moon and proto
# - git is necessary for moon to install some binaries (uv)
RUN apt update && apt install -y curl git
```

- modification of the generated CMD (from `CMD moon run api:run-in-docker` to `CMD ["moon", "run", "api:run-in-docker"]`) to avoid the following `docker` warning:

```text
 1 warning found (use docker --debug to expand):
 - JSONArgsRecommended: JSON arguments recommended for CMD to prevent unintended behavior related to OS signals (line 51)
```

### Build the image

```sh
# build the image
$ docker build -t api-with-moon -f api/Dockerfile.api .
```

### Running the container with a moon task makes uv reinstall the dependencies

```sh
# run the container
$ docker run --rm -it -p 8080:8080 api-with-moon:latest
▪▪▪▪ uv venv
Using CPython 3.12.9 interpreter at: /root/.proto/bin/python
Creating virtual environment at: .venv
▪▪▪▪ uv sync
uv sync --no-python-downloads --no-managed-python (in ./api)
Resolved 37 packages in 5ms
Prepared 35 packages in 454ms
Installed 35 packages in 25ms
 + annotated-types==0.7.0
 + anyio==4.11.0
 + certifi==2025.8.3
 + click==8.3.0
 + dnspython==2.8.0
 + email-validator==2.3.0
 + fastapi==0.118.0
 + fastapi-cli==0.0.13
 + h11==0.16.0
 + httpcore==1.0.9
 + httptools==0.6.4
 + httpx==0.28.1
 + idna==3.10
 + jinja2==3.1.6
 + markdown-it-py==4.0.0
 + markupsafe==3.0.3
 + mdurl==0.1.2
 + pydantic==2.11.9
 + pydantic-core==2.33.2
 + pygments==2.19.2
 + python-dotenv==1.1.1
 + python-multipart==0.0.20
 + pyyaml==6.0.3
 + rich==14.1.0
 + rich-toolkit==0.15.1
 + shellingham==1.5.4
 + sniffio==1.3.1
 + starlette==0.48.0
 + typer==0.19.2
 + typing-extensions==4.15.0
 + typing-inspection==0.4.1
 + uvicorn==0.37.0
 + uvloop==0.21.0
 + watchfiles==1.1.0
 + websockets==15.0.1
▪▪▪▪ api:run-in-docker
INFO:     Started server process [148]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8080 (Press CTRL+C to quit)
```

## Expected behavior when the container starts: no recreation of the virtual environment

I modified the final stage of the [api/Dockerfile.api-without-moon-cmd](api/Dockerfile.api-without-moon-cmd) as follows (`WORKDIR` set to the `api` project, `CMD` with the `uv run` command):

```Dockerfile
#### START STAGE
#### Runs the project.

FROM base AS start

# Copy built sources
COPY --from=build /root/.proto /root/.proto
COPY --from=build /app /app

WORKDIR /app/api
CMD ["uv", "run", "uvicorn", "main:app", "--header", "server:undisclosed", "--host", "0.0.0.0", "--port", "8080"]
```

Building the image and running the container:

```sh
# builds the image
$ docker build -t api-with-moon-without-moon-cmd -f api/Dockerfile.api-without-moon-cmd .

# runs the container
$ docker run --rm -it -p 8080:8080 api-with-moon-without-moon-cmd:latest
# the container starts instantly without creating a virtual environment neither installing the dependencies
INFO:     Started server process [10]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8080 (Press CTRL+C to quit)
```

## Log moon traces when running the container

The [api/Dockerfile.api-with-logs](api/Dockerfile.api-with-logs) alternate Dockerfile has a modified `CMD` to activate `moon` log traces:

```Dockerfile
#### START STAGE
#### Runs the project.

FROM base AS start

# Copy built sources
COPY --from=build /root/.proto /root/.proto
COPY --from=build /app /app

CMD ["moon", "run", "api:run-in-docker", "--log", "trace", "--logFile", "/app/docker-cmd.logs"]
```

Build and run commands with traces (note: the generated [/app/docker-cmd.logs](docker-cmd.logs) is a bit different):

```sh
$ docker build -t api-with-moon-with-trace -f api/Dockerfile.api-with-logs .
$ docker run --rm -it -p 8080:8080 -v ${PWD}/docker-cmd.logs:/app/docker-cmd.logs -e MOON_COLOR=0 api-with-moon-with-trace:latest

[DEBUG 2025-09-29 14:24:49.301] moon  Running moon v1.40.5 (with ~/.moon/bin/moon)  args=["moon", "run", "api:run-in-docker", "--log", "trace", "--logFile", "/app/docker-cmd.logs"]
[DEBUG 14:24:49.301] moon_app::session  Creating new application session 
[TRACE 14:24:49.301] starbase_console::console  Creating buffered console 
[TRACE 14:24:49.302] starbase::app  Running startup phase 
[TRACE 14:24:49.302] starbase_utils::fs  Writing file  file="/root/.moon/bin/moonx"
[TRACE 14:24:49.314] starbase_utils::fs  Updating file permissions  file="/root/.moon/bin/moonx" mode="0o755"
[DEBUG 14:24:49.314] moon_app::systems::startup  Attempting to find workspace root from current working directory  working_dir="/app"
[TRACE 14:24:49.314] starbase_utils::fs  Traversing upwards to find a file/root  file=".moon" dir="/app"
[DEBUG 14:24:49.314] moon_app::systems::startup  Found workspace root  workspace_root="/app" working_dir="/app"
[DEBUG 14:24:49.314] moon_env  Creating moon environment, detecting store  store="/root/.moon"
[DEBUG 14:24:49.314] proto_core::env  Creating proto environment, detecting store  store="/root/.proto" home="/root"
[DEBUG 14:24:49.314] moon_app::systems::startup  Loading .moon/workspace.{pkl,yml} (required) 
[DEBUG 14:24:49.314] moon_app::systems::startup  Attempting to load .moon/tasks.{pkl,yml} and .moon/tasks/**/*.{pkl,yml} (optional) 
[DEBUG 14:24:49.314] moon_app::systems::startup  Attempting to load .moon/toolchain.{pkl,yml} (optional) 
[DEBUG 14:24:49.315] proto_core::config  Loading .prototools  file="/app/.prototools"
[TRACE 14:24:49.315] starbase_utils::fs  Reading file  file="/app/.prototools"
[DEBUG 14:24:49.315] moon_app::systems::startup  Loaded 0 task configs to inherit  scopes=[]
[DEBUG 14:24:49.315] proto_core::config  Loading .prototools  file="/root/.proto/.prototools"
[TRACE 14:24:49.316] starbase_utils::fs  Opening file  file="/root/.proto/.prototools"
[TRACE 14:24:49.316] starbase_utils::fs_lock  Locking file  file="/root/.proto/.prototools"
[TRACE 14:24:49.316] starbase_utils::fs_lock  Unlocking file  file="/root/.proto/.prototools"
[DEBUG 14:24:49.316] proto_core::file_manager  Loading local config only 
[DEBUG 14:24:49.316] proto_core::file_manager  Merged 1 configs 
[TRACE 14:24:49.317] moon_config::toolchain_config  Inheriting python plugin from proto  plugin="https://github.com/moonrepo/plugins/releases/download/python_tool-v0.14.3/python_tool.wasm"
[TRACE 14:24:49.317] moon_config::toolchain::python_config  Inheriting uv plugin from proto  plugin="https://github.com/moonrepo/plugins/releases/download/python_uv_tool-v0.3.1/python_uv_tool.wasm"
[TRACE 14:24:49.317] starbase_utils::fs  Writing file  file="/root/.moon/id"
[TRACE 14:24:49.317] starbase_utils::fs  Traversing upwards to find a file/root  file=".moon" dir="/app"
[TRACE 14:24:49.317] starbase::app  Running analyze phase 
[DEBUG 14:24:49.317] moon_vcs::gitx::git  Using git as a version control system (using v2 implementation) 
[DEBUG 14:24:49.317] moon_vcs::gitx::git  Attempting to find a .git directory or file  starting_dir="/app"
[DEBUG 14:24:49.317] moon_process::signal::unix  Listening for SIGINT, SIGQUIT, and SIGTERM signals 
[DEBUG 14:24:49.317] moon_vcs::gitx::git  Unable to find .git, falling back to workspace root 
[DEBUG 14:24:49.317] moon_app::systems::analyze  Registering platforms based on toolchain configuration  platforms=[Python]
[DEBUG 14:24:49.317] moon_cache::cache_engine  Creating cache engine  cache_dir="/app/.moon/cache"
[DEBUG 14:24:49.317] moon_cache::hash_engine  Creating hash engine  hashes_dir="/app/.moon/cache/hashes" outputs_dir="/app/.moon/cache/outputs"
[DEBUG 14:24:49.318] moon_cache::state_engine  Creating states engine  states_dir="/app/.moon/cache/states"
[TRACE 14:24:49.318] starbase::app  Running execute phase 
[DEBUG 14:24:49.318] moon_plugin::plugin_registry  Creating plugin registry  plugin="toolchain"
[TRACE 14:24:49.318] warpgate::loader  Creating plugin loader  cache_dir="/root/.moon/plugins/toolchains"
[DEBUG 14:24:49.318] moon_workspace::workspace_builder  Building workspace graph (project and task graphs) 
[DEBUG 14:24:49.318] moon_workspace::workspace_builder  Using configured project sources  sources=[(api, "api")]
[DEBUG 14:24:49.318] moon_workspace::workspace_builder  Loading projects 
[TRACE 14:24:49.318] moon_workspace::workspace_builder  Attempting to load api/moon.{pkl,yml} (optional)  project_id="api"
[DEBUG 14:24:49.318] moon_cache_item::cache_item  Cache miss, item does not exist  cache="/app/.moon/cache/states/moonVersionCheck.json"
[TRACE 14:24:49.318] starbase_utils::net  Checking for an internet connection  timeout=750
[DEBUG 14:24:49.319] moon_workspace::workspace_builder  Loaded 1 projects 
[DEBUG 14:24:49.319] moon_workspace::workspace_builder  Extending project graph 
[DEBUG 14:24:49.319] moon_python_platform::python_platform  Loading names (aliases) from project pyproject.toml's 
[TRACE 14:24:49.319] log  Loading /app/api/pyproject.toml  log.target="moon:lang:config" log.module_path="moon_python_lang::uv::cache_container" log.file="legacy/python/lang/src/uv.rs" log.line=13
[TRACE 14:24:49.319] starbase_utils::fs  Reading file  file="/app/api/pyproject.toml"
[TRACE 14:24:49.319] starbase_utils::toml  Parsing TOML 
[TRACE 14:24:49.319] starbase_utils::net::offline  Resolving 1.1.1.1:53 
[DEBUG 14:24:49.319] moon_workspace::workspace_builder  Loaded 0 project aliases 
[TRACE 14:24:49.319] starbase_utils::glob  Finding files  dir="/app/.moon" globs=["*.{pkl,yml}"]
[TRACE 14:24:49.322] starbase_utils::fs  Reading directory  dir="/app/.moon"
[TRACE 14:24:49.322] starbase_utils::glob  Found 2 in 2.6928ms  dir="/app/.moon" results=Some(["/app/.moon/toolchain.yml", "/app/.moon/workspace.yml"])
[TRACE 14:24:49.322] starbase_utils::glob_cache  Writing 2 files to cache  dir="/app/.moon" globs=["*.{pkl,yml}"]
[TRACE 14:24:49.322] starbase_utils::glob  Finding files  dir="/app/.moon/tasks" globs=["**/*.{pkl,yml}"]
[TRACE 14:24:49.324] starbase_utils::glob  Found 0 in 2.057671ms  dir="/app/.moon/tasks" results=Some([])
[TRACE 14:24:49.324] starbase_utils::glob_cache  Writing 0 files to cache  dir="/app/.moon/tasks" globs=["**/*.{pkl,yml}"]
[DEBUG 14:24:49.324] moon_workspace::workspace_builder  Building project api  project_id="api"
[TRACE 14:24:49.324] moon_project_builder::project_builder  Building project api from source  project_id="api" source="api"
[TRACE 14:24:49.324] moon_project_builder::project_builder  Unknown toolchain, inferring from project language  project_id="api" language=Python toolchains=["python"]
[TRACE 14:24:49.324] moon_project_builder::project_builder  Inheriting global file groups and tasks  project_id="api" lookup=["*", "backend", "backend-application", "python", "python-backend", "python-application", "python-backend-application"]
[DEBUG 14:24:49.325] moon_python_platform::python_platform  Scanning api for implicit dependency relations 
[TRACE 14:24:49.325] moon_project_builder::project_builder  Building tasks  project_id="api"
[TRACE 14:24:49.325] moon_task_builder::tasks_builder  Filtering global tasks  project_id="api" task_ids=[]
[TRACE 14:24:49.325] moon_task_builder::tasks_builder  Loading local tasks  project_id="api" task_ids=["dev", "run-in-docker"]
[TRACE 14:24:49.325] moon_task_builder::tasks_builder  Building task run-in-docker  task_target="api:run-in-docker"
[TRACE 14:24:49.325] moon_task_builder::tasks_builder  Inheriting global implicit inputs  task_target="api:run-in-docker" inputs=["/.moon/*.{pkl,yml}"]
[TRACE 14:24:49.325] moon_task_builder::tasks_builder  No inputs configured, defaulting to **/* (from project)  task_target="api:run-in-docker"
[TRACE 14:24:49.328] moon_task_builder::tasks_builder  Building task dev  task_target="api:dev"
[TRACE 14:24:49.328] moon_task_builder::tasks_builder  Marking task as local (using server preset)  task_target="api:dev"
[TRACE 14:24:49.328] moon_task_builder::tasks_builder  Inheriting global implicit inputs  task_target="api:dev" inputs=["/.moon/*.{pkl,yml}"]
[TRACE 14:24:49.328] moon_task_builder::tasks_builder  No inputs configured, defaulting to **/* (from project)  task_target="api:dev"
[TRACE 14:24:49.328] moon_project_builder::project_builder  Building project dependencies  project_id="api"
[TRACE 14:24:49.328] moon_project_builder::project_builder  Building file groups  project_id="api"
[TRACE 14:24:49.328] moon_project_builder::project_builder  Inheriting global file groups  project_id="api" groups=[]
[TRACE 14:24:49.328] moon_project_builder::project_builder  Using local file groups  project_id="api" groups=[]
[DEBUG 14:24:49.328] moon_workspace::workspace_builder  Enforcing project constraints 
[DEBUG 14:24:49.328] moon_project_graph::project_graph  Creating project graph 
[DEBUG 14:24:49.328] moon_task_graph::task_graph  Creating task graph 
[DEBUG 14:24:49.328] moon_plugin::plugin_registry  Creating plugin registry  plugin="extension"
[TRACE 14:24:49.328] warpgate::loader  Creating plugin loader  cache_dir="/root/.moon/plugins/extensions"
[DEBUG 14:24:49.328] moon_action_graph::action_graph_builder  Building action graph 
[DEBUG 14:24:49.328] moon_task_expander::task_expander  Expanding task api:run-in-docker  task_target="api:run-in-docker"
[TRACE 14:24:49.328] moon_task_expander::task_expander  Expanding tokens and variables in command  task_target="api:run-in-docker" command="uv"
[TRACE 14:24:49.328] moon_task_expander::task_expander  Expanding environment variables  task_target="api:run-in-docker" env={}
[TRACE 14:24:49.328] moon_task_expander::task_expander  Expanding inputs into file system paths  task_target="api:run-in-docker" inputs=["**/*", "/.moon/*.{pkl,yml}"]
[TRACE 14:24:49.328] moon_task_expander::task_expander  Expanding tokens and variables in args  task_target="api:run-in-docker" args=["run", "uvicorn", "main:app", "--header", "server:undisclosed", "--host", "0.0.0.0", "--port", "8080"]
[DEBUG 14:24:49.328] moon_project_expander::project_expander  Expanding project api  project_id="api"
[DEBUG 14:24:49.328] moon_action_graph::action_graph_builder  Adding SyncWorkspace to graph  index=0
[DEBUG 14:24:49.328] moon_action_graph::action_graph_builder  Adding SyncProject(api) to graph  index=1
[TRACE 14:24:49.328] moon_action_graph::action_graph_builder  Linking requirements for index  index=1 requires=[0]
[DEBUG 14:24:49.328] moon_action_graph::action_graph_builder  Adding SetupProto(0.53.0) to graph  index=2
[DEBUG 14:24:49.328] moon_action_graph::action_graph_builder  Adding SetupToolchain(python:3.12.9) to graph  index=3
[TRACE 14:24:49.328] moon_action_graph::action_graph_builder  Linking requirements for index  index=3 requires=[0, 2]
[DEBUG 14:24:49.328] moon_action_graph::action_graph_builder  Project api is not within the dependency manager workspace, dependencies will be installed within the project instead of the root 
[DEBUG 14:24:49.328] moon_action_graph::action_graph_builder  Adding InstallProjectDeps(python:3.12.9, api) to graph  index=4
[TRACE 14:24:49.328] moon_action_graph::action_graph_builder  Linking requirements for index  index=4 requires=[0, 3]
[DEBUG 14:24:49.328] moon_action_graph::action_graph_builder  Adding RunPersistentTask(api:run-in-docker) to graph  index=5
[TRACE 14:24:49.328] moon_action_graph::action_graph_builder  Linking requirements for index  index=5 requires=[1, 4]
[DEBUG 14:24:49.328] moon_action_graph::action_graph  Creating action graph 
[DEBUG 14:24:49.328] moon_action_pipeline::action_pipeline  Creating pipeline to run actions 
[DEBUG 14:24:49.329] moon_action_pipeline::action_pipeline  Registering event subscribers 
[DEBUG 14:24:49.329] moon_action_pipeline::action_pipeline  Subscribing remote services 
[DEBUG 14:24:49.329] moon_action_pipeline::action_pipeline  Subscribing run reports and estimates 
[DEBUG 14:24:49.329] moon_action_pipeline::action_pipeline  Subscribing cache cleanup (runner.autoCleanCache enabled)  lifetime="7 days"
[DEBUG 14:24:49.329] moon_action_pipeline::action_pipeline  Subscribing telemetry 
[DEBUG 14:24:49.329] moon_action_pipeline::action_pipeline  Starting pipeline  total_actions=6 concurrency=12
[DEBUG 14:24:49.329] moon_action_graph::action_graph  Sorting action graph topologically  order=[0, 1, 2, 3, 4, 5]
[DEBUG 14:24:49.329] moon_action_graph::action_graph  Grouping action graph based on priority  critical=[0, 1, 2, 3, 4] high=[] normal=[5] low=[]
[DEBUG 14:24:49.329] moon_action_pipeline::action_pipeline  Dispatching jobs in the pipeline  total_jobs=6
[DEBUG 14:24:49.329] moon_action_pipeline::action_pipeline  Waiting for jobs to return results 
[TRACE 14:24:49.329] moon_action_pipeline::job_dispatcher  Dispatching job  index=0
[TRACE 14:24:49.329] moon_action_pipeline::job_dispatcher  Dispatching job  index=2
[TRACE 14:24:49.329] moon_action_pipeline::action_runner  Running action SetupProto(0.53.0)  index=2
[DEBUG 14:24:49.329] moon_actions::actions::setup_proto  Checking if proto is installed  proto="/root/.proto/tools/proto/0.53.0/proto"
[DEBUG 14:24:49.329] moon_actions::actions::setup_proto  proto has already been installed! 
[TRACE 14:24:49.329] moon_action_pipeline::action_runner  Ran action SetupProto(0.53.0) in 58.532µs  index=2 status=Skipped
[TRACE 14:24:49.329] moon_action_pipeline::action_runner  Running action SyncWorkspace  index=0
[TRACE 14:24:49.329] starbase_utils::fs_lock  Locking file  file="/app/.moon/cache/locks/sync-workspace.lock"
[TRACE 14:24:49.329] starbase_utils::fs  Creating file without truncating  file="/app/.moon/cache/locks/sync-workspace.lock"
[TRACE 14:24:49.338] starbase_utils::fs_lock  Waiting to acquire lock  lock="/app/.moon/cache/locks/sync-workspace.lock"
[TRACE 14:24:49.338] starbase_utils::fs_lock  Acquired lock, writing PID  lock="/app/.moon/cache/locks/sync-workspace.lock" pid=1
[TRACE 14:24:49.338] starbase_utils::net  Online! 
[DEBUG 14:24:49.338] moon_actions::actions::sync_workspace  Syncing workspace 
[DEBUG 14:24:49.338] moon_api::launchpad  Checking for a new version of moon  current_version="1.40.5" manifest_url="https://launch.moonrepo.app/moon/check_version"
[DEBUG 14:24:49.338] moon_actions::actions::sync_workspace  Syncing config schemas 
[TRACE 14:24:49.338] moon_hash::hasher  Created new content hasher  label="config-schemas"
[TRACE 14:24:49.338] moon_hash::hasher  Adding content to hasher  label="config-schemas"
[TRACE 14:24:49.338] starbase_utils::json  Formatting JSON 
[DEBUG 14:24:49.338] moon_hash::hasher  Generated content hash  label="config-schemas" hash="a2ffe1b384b565c723282d7a5a79fefcf4b622e5178042163373ff673da73814"
[DEBUG 14:24:49.369] moon_cache::hash_engine  Saving hash manifest  label="config-schemas" manifest="/app/.moon/cache/hashes/a2ffe1b384b565c723282d7a5a79fefcf4b622e5178042163373ff673da73814.json"
[TRACE 14:24:49.369] starbase_utils::fs  Writing file  file="/app/.moon/cache/hashes/a2ffe1b384b565c723282d7a5a79fefcf4b622e5178042163373ff673da73814.json"
[TRACE 14:24:49.372] starbase_utils::fs_lock  Unlocking path  path="/app/.moon/cache/locks/sync-workspace.lock"
[TRACE 14:24:49.372] starbase_utils::fs  Removing file  file="/app/.moon/cache/locks/sync-workspace.lock"
[TRACE 14:24:49.372] moon_action_pipeline::action_runner  Ran action SyncWorkspace in 43.40947ms  index=0 status=Passed
[TRACE 14:24:49.372] moon_action_pipeline::job_dispatcher  Dispatching job  index=1
[TRACE 14:24:49.372] moon_action_pipeline::job_dispatcher  Dispatching job  index=3
[TRACE 14:24:49.372] moon_action_pipeline::action_runner  Running action SyncProject(api)  index=1
[TRACE 14:24:49.373] moon_action_pipeline::action_runner  Running action SetupToolchain(python:3.12.9)  index=3
[DEBUG 14:24:49.373] moon_task_expander::task_expander  Expanding task api:dev  task_target="api:dev"
[TRACE 14:24:49.373] moon_task_expander::task_expander  Expanding tokens and variables in command  task_target="api:dev" command="uv"
[TRACE 14:24:49.373] starbase_utils::fs_lock  Locking file  file="/app/.moon/cache/locks/setupToolchain-python-3.12.9.lock"
[TRACE 14:24:49.373] moon_task_expander::task_expander  Expanding environment variables  task_target="api:dev" env={}
[TRACE 14:24:49.373] moon_task_expander::task_expander  Expanding inputs into file system paths  task_target="api:dev" inputs=["**/*", "/.moon/*.{pkl,yml}"]
[TRACE 14:24:49.373] starbase_utils::fs  Creating file without truncating  file="/app/.moon/cache/locks/setupToolchain-python-3.12.9.lock"
[TRACE 14:24:49.373] moon_task_expander::task_expander  Expanding tokens and variables in args  task_target="api:dev" args=["run", "uvicorn", "main:app", "--header", "server:undisclosed", "--host", "0.0.0.0", "--port", "8080", "--reload"]
[TRACE 14:24:49.373] starbase_utils::fs_lock  Waiting to acquire lock  lock="/app/.moon/cache/locks/setupToolchain-python-3.12.9.lock"
[DEBUG 14:24:49.373] moon_cache::state_engine  Writing project snapshot  cache="/app/.moon/cache/states/api/snapshot.json"
[TRACE 14:24:49.373] starbase_utils::fs_lock  Acquired lock, writing PID  lock="/app/.moon/cache/locks/setupToolchain-python-3.12.9.lock" pid=1
[TRACE 14:24:49.373] starbase_utils::json  Writing JSON file  file="/app/.moon/cache/states/api/snapshot.json"
[DEBUG 14:24:49.373] moon_actions::actions::setup_toolchain  Setting up python 3.12.9 toolchain 
[DEBUG 14:24:49.373] moon_cache_item::cache_item  Cache hit, reading item  cache="/app/.moon/cache/states/setupToolchain-python-3.12.9.json"
[TRACE 14:24:49.373] starbase_utils::fs  Writing file  file="/app/.moon/cache/states/api/snapshot.json"
[TRACE 14:24:49.373] starbase_utils::fs  Reading file  file="/app/.moon/cache/states/setupToolchain-python-3.12.9.json"
[TRACE 14:24:49.373] starbase_utils::json  Reading JSON file  file="/app/.moon/cache/states/setupToolchain-python-3.12.9.json"
[DEBUG 14:24:49.373] proto_core::file_manager  Merging loaded configs without global 
[DEBUG 14:24:49.374] proto_core::file_manager  Merged 1 configs 
[TRACE 14:24:49.374] warpgate::loader  Creating plugin loader  cache_dir="/root/.proto/plugins"
[TRACE 14:24:49.374] warpgate::loader  Loading plugin python  id="python" locator="https://github.com/moonrepo/plugins/releases/download/python_tool-v0.14.3/python_tool.wasm"
[TRACE 14:24:49.374] warpgate::protocols::http  Downloading plugin from URL  id="python" from="https://github.com/moonrepo/plugins/releases/download/python_tool-v0.14.3/python_tool.wasm"
[TRACE 14:24:49.374] starbase_utils::fs  Reading file metadata  file="/root/.proto/plugins/python-184c938c286fd6d2443a75054f20cb85301427c3794f5c132e9e948d7b8476d6.wasm"
[TRACE 14:24:49.374] warpgate::loader  Plugin already acquired and cached  id="python" path="/root/.proto/plugins/python-184c938c286fd6d2443a75054f20cb85301427c3794f5c132e9e948d7b8476d6.wasm"
[TRACE 14:24:49.374] warpgate::plugin  Storing plugin identifier  id="python"
[TRACE 14:24:49.377] warpgate::plugin  Storing host environment  id="python" env={"arch":"x64","ci":false,"libc":"gnu","os":"linux","home_dir":{"path":"/userhome/","virtual_prefix":"/userhome","real_prefix":"/root"}}
[TRACE 14:24:49.377] starbase_utils::json  Formatting JSON 
[TRACE 14:24:49.377] proto_core::loader  Storing proto tool configuration  config={"backend":"uv"}
[DEBUG 14:24:49.377] proto_core::tool  Creating tool python and instantiating plugin 
[DEBUG 14:24:49.377] warpgate::clients::http  Creating HTTP client 
[DEBUG 14:24:49.380] moon_actions::actions::sync_project  Syncing project api 
[TRACE 14:24:49.380] starbase_utils::fs_lock  Locking file  file="/app/.moon/cache/locks/sync-project-api.lock"
[TRACE 14:24:49.380] starbase_utils::fs  Creating file without truncating  file="/app/.moon/cache/locks/sync-project-api.lock"
[TRACE 14:24:49.380] starbase_utils::fs_lock  Waiting to acquire lock  lock="/app/.moon/cache/locks/sync-project-api.lock"
[TRACE 14:24:49.380] starbase_utils::fs_lock  Acquired lock, writing PID  lock="/app/.moon/cache/locks/sync-project-api.lock" pid=1
[TRACE 14:24:49.380] starbase_utils::fs_lock  Unlocking path  path="/app/.moon/cache/locks/sync-project-api.lock"
[TRACE 14:24:49.380] starbase_utils::fs  Removing file  file="/app/.moon/cache/locks/sync-project-api.lock"
[TRACE 14:24:49.380] moon_action_pipeline::action_runner  Ran action SyncProject(api) in 7.611694ms  index=1 status=Passed
[TRACE 14:24:49.388] warpgate::clients::http  Applying middleware to client 
[DEBUG 14:24:49.388] warpgate::clients::http  Created HTTP client 
[TRACE 14:24:49.388] warpgate::plugin  Creating plugin container  id="python"
[TRACE 14:24:49.615] warpgate::plugin  Created plugin container  id="python" plugin="6d4c0c27-0394-4762-ae0b-68dfdad3da12"
[DEBUG 14:24:49.615] proto_core::tool  Created tool python and its WASM runtime 
[TRACE 14:24:49.615] warpgate::plugin  Calling guest function register_tool  id="python" plugin="6d4c0c27-0394-4762-ae0b-68dfdad3da12" input={"id":"python"}
[TRACE 14:24:49.615] warpgate::plugin  Called guest function register_tool  id="python" plugin="6d4c0c27-0394-4762-ae0b-68dfdad3da12" output={"default_install_strategy":"download-prebuilt","inventory":{},"minimum_proto_version":"0.46.0","name":"Python","plugin_version":"0.14.3","type":"language","unstable":false} elapsed=116.782µs
[DEBUG 14:24:49.615] proto_core::tool_manifest  Loading manifest.json  file="/root/.proto/tools/python/manifest.json"
[TRACE 14:24:49.615] starbase_utils::fs  Opening file  file="/root/.proto/tools/python/manifest.json"
[TRACE 14:24:49.615] starbase_utils::fs_lock  Locking file  file="/root/.proto/tools/python/manifest.json"
[TRACE 14:24:49.615] starbase_utils::fs_lock  Unlocking file  file="/root/.proto/tools/python/manifest.json"
[TRACE 14:24:49.615] warpgate::loader  Loading plugin uv  id="uv" locator="https://github.com/moonrepo/plugins/releases/download/python_uv_tool-v0.3.1/python_uv_tool.wasm"
[TRACE 14:24:49.615] warpgate::protocols::http  Downloading plugin from URL  id="uv" from="https://github.com/moonrepo/plugins/releases/download/python_uv_tool-v0.3.1/python_uv_tool.wasm"
[TRACE 14:24:49.615] starbase_utils::fs  Reading file metadata  file="/root/.proto/plugins/uv-033cd75f41e5818644c23d54b089bd1263c024353f31a0b97445e09fa332d165.wasm"
[TRACE 14:24:49.615] warpgate::loader  Plugin already acquired and cached  id="uv" path="/root/.proto/plugins/uv-033cd75f41e5818644c23d54b089bd1263c024353f31a0b97445e09fa332d165.wasm"
[TRACE 14:24:49.615] warpgate::plugin  Storing plugin identifier  id="uv"
[TRACE 14:24:49.617] warpgate::plugin  Storing host environment  id="uv" env={"arch":"x64","ci":false,"libc":"gnu","os":"linux","home_dir":{"path":"/userhome/","virtual_prefix":"/userhome","real_prefix":"/root"}}
[DEBUG 14:24:49.617] proto_core::tool  Creating tool uv and instantiating plugin 
[TRACE 14:24:49.617] warpgate::plugin  Creating plugin container  id="uv"
[TRACE 14:24:49.817] warpgate::plugin  Created plugin container  id="uv" plugin="81d4d513-9253-4199-9588-d82ffdd19089"
[DEBUG 14:24:49.817] proto_core::tool  Created tool uv and its WASM runtime 
[TRACE 14:24:49.817] warpgate::plugin  Calling guest function register_tool  id="uv" plugin="81d4d513-9253-4199-9588-d82ffdd19089" input={"id":"uv"}
[TRACE 14:24:49.817] warpgate::plugin  Called guest function register_tool  id="uv" plugin="81d4d513-9253-4199-9588-d82ffdd19089" output={"default_install_strategy":"download-prebuilt","inventory":{},"minimum_proto_version":"0.46.0","name":"uv","plugin_version":"0.3.1","self_upgrade_commands":["self upgrade"],"type":"command-line","unstable":false} elapsed=83.708µs
[DEBUG 14:24:49.817] proto_core::tool_manifest  Loading manifest.json  file="/root/.proto/tools/uv/manifest.json"
[TRACE 14:24:49.817] starbase_utils::fs  Opening file  file="/root/.proto/tools/uv/manifest.json"
[TRACE 14:24:49.817] starbase_utils::fs_lock  Locking file  file="/root/.proto/tools/uv/manifest.json"
[TRACE 14:24:49.817] starbase_utils::fs_lock  Unlocking file  file="/root/.proto/tools/uv/manifest.json"
[DEBUG 14:24:49.817] proto_core::flow::resolve  Resolving a semantic version or alias  tool="python" initial_version="3.12.9"
[DEBUG 14:24:49.817] proto_core::flow::resolve  Resolved to 3.12.9 (without validation)  tool="python" spec="3.12.9"
[DEBUG 14:24:49.817] proto_core::flow::setup  Checking if tool is installed  tool="python" install_dir="/root/.proto/tools/python/3.12.9"
[DEBUG 14:24:49.817] proto_core::flow::setup  Tool has already been installed, locating binaries and shims  tool="python" install_dir="/root/.proto/tools/python/3.12.9"
[TRACE 14:24:49.817] warpgate::plugin  Calling guest function locate_executables  id="python" plugin="6d4c0c27-0394-4762-ae0b-68dfdad3da12" input={"context":{"proto_version":"0.53.0","temp_dir":{"path":"/proto/temp/python/3.12.9","virtual_prefix":"/proto","real_prefix":"/root/.proto"},"tool_dir":{"path":"/proto/tools/python/3.12.9","virtual_prefix":"/proto","real_prefix":"/root/.proto"},"version":"3.12.9"},"install_dir":{"path":"/proto/tools/python/3.12.9","virtual_prefix":"/proto","real_prefix":"/root/.proto"}}
[TRACE 14:24:49.818] warpgate::plugin  Called guest function locate_executables  id="python" plugin="6d4c0c27-0394-4762-ae0b-68dfdad3da12" output={"exes":{"pip":{"no_bin":true,"shim_before_args":["-m","pip"]},"python":{"exe_path":"bin/python","primary":true}},"exes_dirs":["bin"],"globals_lookup_dirs":["$TOOL_DIR/bin","$HOME/.local/bin"]} elapsed=535.355µs
[DEBUG 14:24:49.818] log  Python has already been setup  log.target="moon_python_tool::python_tool" log.module_path="moon_python_tool::python_tool" log.file="legacy/python/tool/src/python_tool.rs" log.line=250
[DEBUG 14:24:49.818] proto_core::flow::locate  Locating globals directories for tool  tool="python"
[DEBUG 14:24:49.818] proto_core::flow::locate  Located possible globals directories  tool="python" dirs=["/root/.proto/tools/python/3.12.9/bin", "/root/.local/bin"]
[DEBUG 14:24:49.818] proto_core::flow::resolve  Resolving a semantic version or alias  tool="uv" initial_version="0.8.22"
[DEBUG 14:24:49.818] proto_core::flow::resolve  Resolved to 0.8.22 (without validation)  tool="uv" spec="0.8.22"
[DEBUG 14:24:49.818] proto_core::flow::setup  Checking if tool is installed  tool="uv" install_dir="/root/.proto/tools/uv/0.8.22"
[DEBUG 14:24:49.818] proto_core::flow::setup  Tool has already been installed, locating binaries and shims  tool="uv" install_dir="/root/.proto/tools/uv/0.8.22"
[TRACE 14:24:49.818] warpgate::plugin  Calling guest function locate_executables  id="uv" plugin="81d4d513-9253-4199-9588-d82ffdd19089" input={"context":{"proto_version":"0.53.0","temp_dir":{"path":"/proto/temp/uv/0.8.22","virtual_prefix":"/proto","real_prefix":"/root/.proto"},"tool_dir":{"path":"/proto/tools/uv/0.8.22","virtual_prefix":"/proto","real_prefix":"/root/.proto"},"version":"0.8.22"},"install_dir":{"path":"/proto/tools/uv/0.8.22","virtual_prefix":"/proto","real_prefix":"/root/.proto"}}
[TRACE 14:24:49.818] warpgate::plugin  Called guest function locate_executables  id="uv" plugin="81d4d513-9253-4199-9588-d82ffdd19089" output={"exes":{"uvx":{"exe_path":"uvx"},"uv":{"exe_path":"uv","primary":true}},"globals_lookup_dirs":["$UV_TOOL_BIN_DIR","$XDG_BIN_HOME","$XDG_DATA_HOME/../bin","$HOME/.local/bin"]} elapsed=454.949µs
[DEBUG 14:24:49.818] proto_core::flow::link  Creating shims as they either do not exist, or are outdated  tool="uv" shims_dir="/root/.proto/shims" shim_version=18
[DEBUG 14:24:49.819] proto_core::tool_manifest  Saving manifest  file="/root/.proto/tools/uv/manifest.json"
[TRACE 14:24:49.819] starbase_utils::fs  Creating file without truncating  file="/root/.proto/tools/uv/manifest.json"
[TRACE 14:24:49.823] starbase_utils::json  Parsing JSON 
[DEBUG 14:24:49.826] moon_cache_item::cache_item  Writing cache item  cache="/app/.moon/cache/states/moonVersionCheck.json"
[TRACE 14:24:49.826] starbase_utils::json  Writing JSON file  file="/app/.moon/cache/states/moonVersionCheck.json"
[TRACE 14:24:49.826] starbase_utils::fs  Writing file  file="/app/.moon/cache/states/moonVersionCheck.json"
[TRACE 14:24:49.837] starbase_utils::fs_lock  Locking file exclusively  file="/root/.proto/tools/uv/manifest.json"
[TRACE 14:24:49.837] starbase_utils::fs_lock  Writing file  file="/root/.proto/tools/uv/manifest.json"
[TRACE 14:24:49.837] starbase_utils::fs_lock  Unlocking file exclusively  file="/root/.proto/tools/uv/manifest.json"
[TRACE 14:24:49.837] starbase_utils::fs  Reading bytes of file  file="/root/.proto/tools/proto/0.53.0/proto-shim"
[DEBUG 14:24:49.842] proto_core::flow::link  Creating shim  tool="uv" shim="/root/.proto/shims/uvx" shim_version=18
[DEBUG 14:24:49.842] proto_core::flow::link  Creating shim  tool="uv" shim="/root/.proto/shims/uv" shim_version=18
[TRACE 14:24:49.842] starbase_utils::fs  Opening file  file="/root/.proto/shims/registry.json"
[TRACE 14:24:49.842] starbase_utils::fs_lock  Locking file  file="/root/.proto/shims/registry.json"
[TRACE 14:24:49.842] starbase_utils::fs_lock  Unlocking file  file="/root/.proto/shims/registry.json"
[DEBUG 14:24:49.843] proto_core::flow::locate  Locating globals directories for tool  tool="uv"
[DEBUG 14:24:49.843] proto_core::flow::locate  Located possible globals directories  tool="uv" dirs=["/root/.local/bin"]
[DEBUG 14:24:49.843] log  uv has already been setup  log.target="moon_python_tool::uv_tool" log.module_path="moon_python_tool::uv_tool" log.file="legacy/python/tool/src/uv_tool.rs" log.line=104
[DEBUG 14:24:49.843] moon_cache_item::cache_item  Writing cache item  cache="/app/.moon/cache/states/setupToolchain-python-3.12.9.json"
[TRACE 14:24:49.843] starbase_utils::json  Writing JSON file  file="/app/.moon/cache/states/setupToolchain-python-3.12.9.json"
[TRACE 14:24:49.843] starbase_utils::fs  Writing file  file="/app/.moon/cache/states/setupToolchain-python-3.12.9.json"
[TRACE 14:24:49.846] starbase_utils::fs_lock  Unlocking path  path="/app/.moon/cache/locks/setupToolchain-python-3.12.9.lock"
[TRACE 14:24:49.846] starbase_utils::fs  Removing file  file="/app/.moon/cache/locks/setupToolchain-python-3.12.9.lock"
[TRACE 14:24:49.846] moon_action_pipeline::action_runner  Ran action SetupToolchain(python:3.12.9) in 473.736953ms  index=3 status=Skipped
[TRACE 14:24:49.846] moon_action_pipeline::job_dispatcher  Dispatching job  index=4
[TRACE 14:24:49.847] moon_action_pipeline::action_runner  Running action InstallProjectDeps(python:3.12.9, api)  index=4
[TRACE 14:24:49.847] starbase_utils::fs_lock  Locking file  file="/app/.moon/cache/locks/installDeps-python-api.lock"
[TRACE 14:24:49.847] starbase_utils::fs  Creating file without truncating  file="/app/.moon/cache/locks/installDeps-python-api.lock"
[TRACE 14:24:49.847] starbase_utils::fs_lock  Waiting to acquire lock  lock="/app/.moon/cache/locks/installDeps-python-api.lock"
[TRACE 14:24:49.847] starbase_utils::fs_lock  Acquired lock, writing PID  lock="/app/.moon/cache/locks/installDeps-python-api.lock" pid=1
[TRACE 14:24:49.847] starbase_utils::fs  Reading file metadata  file="/app/api/uv.lock"
[DEBUG 14:24:49.847] moon_cache_item::cache_item  Cache hit, reading item  cache="/app/.moon/cache/states/api/installDeps-python.json"
[TRACE 14:24:49.847] starbase_utils::fs  Reading file  file="/app/.moon/cache/states/api/installDeps-python.json"
[TRACE 14:24:49.848] starbase_utils::json  Reading JSON file  file="/app/.moon/cache/states/api/installDeps-python.json"
[DEBUG 14:24:49.848] moon_actions::actions::install_deps  Installing python 3.12.9 dependencies in /app/api 
[TRACE 14:24:49.848] starbase_utils::fs  Traversing upwards to find a file/root  file="pyproject.toml" dir="/app/api"
[TRACE 14:24:49.848] starbase_utils::fs  Reading file  file="/app/api/.venv/pyvenv.cfg"
[TRACE 14:24:49.848] starbase_utils::fs  Removing directory  dir="/app/api/.venv"
[DEBUG 14:24:50.532] starbase_shell::shell  Attempting to detect the current shell 
[DEBUG 14:24:50.532] starbase_shell::shell  Detecting from operating system 
[DEBUG 14:24:50.533] starbase_shell::shell  Could not detect a shell! 
[DEBUG 14:24:50.533] starbase_shell::shell  Defaulting to bash shell 
[DEBUG 14:24:50.534] moon_process::exec_command  Running command /usr/bin/bash -c 'uv venv ".venv" --no-python-downloads --no-managed-python'  pid=43 shell="bash" env={} cwd="/app/api"
▪▪▪▪ uv venv
Using CPython 3.12.9 interpreter at: /root/.proto/bin/python
Creating virtual environment at: .venv
[TRACE 14:24:50.667] moon_process::exec_command  Ran command in 133.942423ms  pid=43
[TRACE 14:24:50.667] starbase_utils::fs  Traversing upwards to find a file/root  file=".moon" dir="/app"
[TRACE 14:24:50.667] starbase_utils::fs  Traversing upwards to find a file/root  file=".venv" dir="/app/api"
[DEBUG 14:24:50.668] moon_process::exec_command  Running command /usr/bin/bash -c 'uv sync --no-python-downloads --no-managed-python'  pid=47 shell="bash" env={} cwd="/app/api"
▪▪▪▪ uv sync
uv sync --no-python-downloads --no-managed-python (in ./api)
Resolved 37 packages in 0.98ms
Prepared 35 packages in 499ms
Installed 35 packages in 25ms
 + annotated-types==0.7.0
 + anyio==4.11.0
 + certifi==2025.8.3
 + click==8.3.0
 + dnspython==2.8.0
 + email-validator==2.3.0
 + fastapi==0.118.0
 + fastapi-cli==0.0.13
 + h11==0.16.0
 + httpcore==1.0.9
 + httptools==0.6.4
 + httpx==0.28.1
 + idna==3.10
 + jinja2==3.1.6
 + markdown-it-py==4.0.0
 + markupsafe==3.0.3
 + mdurl==0.1.2
 + pydantic==2.11.9
 + pydantic-core==2.33.2
 + pygments==2.19.2
 + python-dotenv==1.1.1
 + python-multipart==0.0.20
 + pyyaml==6.0.3
 + rich==14.1.0
 + rich-toolkit==0.15.1
 + shellingham==1.5.4
 + sniffio==1.3.1
 + starlette==0.48.0
 + typer==0.19.2
 + typing-extensions==4.15.0
 + typing-inspection==0.4.1
 + uvicorn==0.37.0
 + uvloop==0.21.0
 + watchfiles==1.1.0
 + websockets==15.0.1
[TRACE 14:24:51.490] moon_process::exec_command  Ran command in 822.016275ms  pid=47
[TRACE 14:24:51.490] starbase_utils::fs  Reading file metadata  file="/app/api/uv.lock"
[DEBUG 14:24:51.490] moon_cache_item::cache_item  Writing cache item  cache="/app/.moon/cache/states/api/installDeps-python.json"
[TRACE 14:24:51.490] starbase_utils::json  Writing JSON file  file="/app/.moon/cache/states/api/installDeps-python.json"
[TRACE 14:24:51.490] starbase_utils::fs  Writing file  file="/app/.moon/cache/states/api/installDeps-python.json"
[TRACE 14:24:51.497] starbase_utils::fs_lock  Unlocking path  path="/app/.moon/cache/locks/installDeps-python-api.lock"
[TRACE 14:24:51.497] starbase_utils::fs  Removing file  file="/app/.moon/cache/locks/installDeps-python-api.lock"
[TRACE 14:24:51.497] moon_action_pipeline::action_runner  Ran action InstallProjectDeps(python:3.12.9, api) in 1.649900981s  index=4 status=Passed
[TRACE 14:24:51.497] moon_action_pipeline::job_dispatcher  Dispatching job  index=5
[TRACE 14:24:51.497] moon_action_pipeline::action_pipeline  Marking action as persistent, will defer dispatch  index=5
[DEBUG 14:24:51.497] moon_action_pipeline::action_pipeline  Running 1 persistent actions  indices=[NodeIndex(5)]
[TRACE 14:24:51.497] moon_action_pipeline::action_runner  Running action RunPersistentTask(api:run-in-docker)  index=5
[DEBUG 14:24:51.497] moon_task_runner::task_runner  Creating a task runner for target  task_target="api:run-in-docker"
[DEBUG 14:24:51.497] moon_cache_item::cache_item  Cache miss, item does not exist  cache="/app/.moon/cache/states/api/run-in-docker/lastRun.json"
[DEBUG 14:24:51.497] moon_task_runner::task_runner  Caching is disabled for task, will not generate a hash, and will attempt to run a command as normal  task_target="api:run-in-docker"
[DEBUG 14:24:51.497] moon_task_runner::task_runner  Building and executing the task command  task_target="api:run-in-docker"
[DEBUG 14:24:51.497] moon_task_runner::command_builder  Creating task child process to execute  task_target="api:run-in-docker" working_dir="/app/api"
[TRACE 14:24:51.497] starbase_utils::fs  Traversing upwards to find a file/root  file=".venv" dir="/app/api"
[DEBUG 14:24:51.497] moon_task_runner::command_executor  Running task (attempt 1 of 1)  task_target="api:run-in-docker" command="uv"
[DEBUG 14:24:51.499] moon_process::exec_command  Running command /usr/bin/bash -c 'uv run uvicorn $'\''main:app'\'' --header $'\''server:undisclosed'\'' --host 0.0.0.0 --port 8080'  pid=128 shell="bash" env={"MOON_TASK_HASH": "", "MOON_TASK_ID": "run-in-docker", "MOON_TASK_RETRY_TOTAL": "1", "MOON_PROJECT_ROOT": "/app/api", "MOON_PROJECT_ID": "api", "MOON_WORKSPACE_ROOT": "/app", "MOON_PROJECT_SNAPSHOT": "/app/.moon/cache/states/api/snapshot.json", "MOON_PROJECT_SOURCE": "api", "MOON_TARGET": "api:run-in-docker", "MOON_WORKING_DIR": "/app", "MOON_CACHE_DIR": "/app/.moon/cache", "MOON_TASK_RETRY_ATTEMPT": "1"} cwd="/app/api"
▪▪▪▪ api:run-in-docker
INFO:     Started server process [149]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8080 (Press CTRL+C to quit)
```

## State evolution of /app/.moon/cache

```sh
$ docker run --rm -it -p 8080:8080 api-with-moon:latest /bin/bash

# size of moon's cache files before running a task (I manually removed details about the schema files)
$ cd /app/.moon/cache
$ find -type f -exec stat --printf='%n %s bytes\n' {} \;

./states/setupToolchain-python-3.12.9.json 110 bytes
./states/api/installDeps-python.json 74 bytes
./hashes/58004f510b0db0efb3b111a9be1bd89e25416569a0b5365ffdd99a5d76ff29e4.json 45 bytes
./CACHEDIR.TAG 147 bytes
./runReport.json 2732 bytes

# run the task
$ cd /app
$ moon r api:run-in-docker

# size of moon's cache files after running the task
$ cd /app/.moon/cache
$ find -type f -exec stat --printf='%n %s bytes\n' {} \;
./states/setupToolchain-python-3.12.9.json 110 bytes
./states/api/installDeps-python.json 74 bytes
./states/api/snapshot.json 4647 bytes
./states/api/run-in-docker/stdout.log 0 bytes
./states/api/run-in-docker/stderr.log 0 bytes
./states/api/run-in-docker/lastRun.json 82 bytes
./states/moonVersionCheck.json 80 bytes
./hashes/58004f510b0db0efb3b111a9be1bd89e25416569a0b5365ffdd99a5d76ff29e4.json 45 bytes
./hashes/a2ffe1b384b565c723282d7a5a79fefcf4b622e5178042163373ff673da73814.json 44 bytes
./CACHEDIR.TAG 147 bytes
./runReport.json 4120 bytes
```
