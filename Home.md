Welcome to the boshtabtab wiki!

Todo:
* test cases
* refactor - Map commands to functions ex:

```sh 
#!/bin/bash
  __-d() {
    getDeployments
}

  foo="-d"

  eval "__$foo"

```
* Order does not matter (-d or -e can be ANYWHERE)
* visual feedback when user hits tab
* sub-options for each command