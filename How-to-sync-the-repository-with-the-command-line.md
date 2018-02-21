If you use the command line you know git better than me. Just don't sync the repository recursively and update instead the submodules separately. These are: _/Svelto/Svelto.Common, Svelto/Svelto.ECS, Svelto/Svelto.Tasks_.

1. `git clone <project-url>`
1. `change to project folder`
1. `git submodule update --init`

this should be enough to have the three folders filled not recursively.