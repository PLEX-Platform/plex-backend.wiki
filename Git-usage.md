With our project we've settled on maintaining a Feature Branch Workflow

This means that we use a main branch, development branch and feature branches. Per featuree a new branch is created, when this feature is finished it will be merged back into the development branch.

This causes the commit graph to become easy to read and trace as well as the use of pull requests leads to a more thoroughly inspected development. Once the feature is checked and ready to be merged it will be merged back into the development.

There will be more merge conflicts to be resolved as a downside, but the work is checked more often and thoroughly so it'll minimize the risks. Merge conflicts also aren't a bad thing, it's just a consequence of having changes.

It also lets us work seperately on features without interrupting eachother or causing issues along the way while creating these features.

We would highly recommend that you continue practicing this workflow while you work on this project.