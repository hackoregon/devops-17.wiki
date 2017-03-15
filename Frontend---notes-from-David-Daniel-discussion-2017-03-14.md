# Summary
Here's the model that David Daniels explained tonight:
- The Platform server will host all five projects plus the civic server (the common code used around each project)
    - the Platform server will host .JS, .CSS and other static assets that are necessary
    - Images may or may not be served from the Platform server - they might be served directly from S3 instead
- each frontend team is expected to generate an NPM package out of their project code
    - that NPM package will include a .JS file (and maybe a .CSS file, if the project absolutely requires unique styles)
- That NPM package can be deployed to NPM (the public registry) - no secrets or other issues are included
- Those NPM packages will be listed as dependencies in the package.json for the Platform server
- When the Platform server build occurs, it will retrieve each project's NPM package and install it into the platform server's app
- All routing to project apps will be handled by the contents of the NPM package - whatever routes are published 

# Browser interaction for a project page
- let's assume that user requests http://server/housing/
- the Platform Server will respond using the platform_client.js
- The response sent will be the equivalent of a page (and all the necessary assets) that results in the browser running e.g. housing.js
- From that point forward, all requests within the /housing/ namespace will be served by the React Router that runs on the client

# Proposed Build Process for a frontend Project
- Project team makes a commit to their GitHub repo
- Travis performs a build of that commit, and runs all configured tests
- If all tests pass, Travis will build and publish a package to NPM
    - As well, any S3-hosted assets will be pushed
- Travis will also perform some kind of commit or PR to the Platform Server repo to signify that a new package version has been published˜

# Proposed Build Process for the Platform Server
- A commit is made to the GitHub repo
    - If a PR is submitted to the repo, then Travis will build but will not automatically deploy
- Travis performs a build of that commit (including pulling all NPM dependencies such as the 5 project's NPM packages)
    - Current thinking is we'll start out by marking each project's package in package.json as requiring ":latest" rather than a specific package version number
    - This may be risky if the project doesn't have any tests to weed out bad packages
- If all tests pass, Travis will publish a Docker container to the Docker repo for Hack Oregon, and the container will be deployed to EC2 Container Service
    - As well, any S3-hosted assets will be pushed

# Assumptions
- we will have a way to pause/stop auto-deploys of the Platform Server to ECS
    - This is especially important ahead of demos outside of the Hack Oregon audience (e.g. to our partners in the City Bureaus)
- Projects won't need unique stylesheets - if they do, they'll publish those in their project's NPM package
- No project will have project-specific images
- Any static assets that are unique to a project will have to be published to some unique hosting location (e.g.  S3 bucket)
- All projects will build test cases that should eliminate possibility of a bad build breaking Staging
- If a project passes its tests, we will automatically publish to NPM
- The platform server's package.json can just require "latest" for each project's package

# Questions
- do we need the additional complexity/capabilities that come with a monorepo solution like Lerna?
- Do we need to worry about pinning versions in the Platform server's dependencies?
- Do we need to worry about collisions/conflicts between projects' build-and-deploy (e.g. one failed build for Budget that causes a problem with a later build of Housing)?
