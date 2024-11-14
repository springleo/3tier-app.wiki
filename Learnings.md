Welcome to the 3tier-app wiki!

### Dockerfile exclusion
To exclude Dockerfile from getting bundled in the image, use .dockerignore containing the following 
```
Dockerfile 
.dockerignore 
node_modules
```

### Pod crashing soon after starting
with error message \
`react-scripts: not found`

To fix,  change CMD in Dockerfile to \
`CMD ["npm", "i", "react-scripts"]`


### Exclude node modules from getting pushed to git repo 
use a .gitignore file meant for nodejs projects
