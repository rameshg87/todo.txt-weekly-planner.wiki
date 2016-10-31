# Weekly planner addon

## Overview

This is an addon for [todo.txt written by ginatrapani](https://github.com/ginatrapani/todo.txt-cli). This addon helps to create a weekly planner using the existing infrastructure in todo.txt.

The basic idea of this planning mechanism is as follows:

1. Before a week begins we dedicate a certain of time for each task groups. For example, I want to spend 30 hours on projects, 5 hours of learning, 5 hours on problem solving and 5 hours on my personal projects. 
2. As the week progresses we finish of the task in various task groups.
3. This todo addon helps to track the current status of every task group against the allocated time and helps to suggest tasks so as to fill up the allocated time for the task group.

We see each of the above in detail in later sections.

## Installing the addon

To install the [addon](https://github.com/ginatrapani/todo.txt-cli/wiki/Creating-and-Installing-Add-ons) for todo.txt, do the following 

    mkdir -p ~/.todo.actions.d 
    git clone https://github.com/rameshg87/todo.txt-weekly-planner ~/.todo.actions.d/wp

## Using the addon

### Adding estimates for each tasks

The very first thing needed is to have estimates for each tasks. Use the "est" tag to indicate the estimated time for the task in minutes.

    design X +office +project est:45

If you already have a list of tasks, you need edit the tasks to add estimates. If you are adding new tasks, you can use the command **todo.sh wp add** to add the task which will force you to have estimate for the added task.

    $ todo.sh wp add "design X +office +project"
    Task is missing estimate !!
    $ todo.sh wp add "design X +office +project est:45"

Finally all the tasks need to have an estimate, something like below:

    $ t ls
    01 design X +office +project est:45
    04 design Y +office +project est:90
    07 learn P +office +learning est:30
    08 learn Q +office +learning est:30
    09 learn R +office +learning est:30
    10 solve L +personal +problemsolving est:45
    11 solve M +personal +problemsolving est:45
    12 solve N +personal +problemsolving est:45
    13 solve O +personal +problemsolving est:45
    02 write code for X +office +project est:30
    05 write code for Y +office +project est:120
    03 write test cases for X +office +project est:30
    06 write test cases for Y +office +project est:120
    --
    TODO: 13 of 13 tasks shown

### Define the time allocated for each task

The file **~/.todo.actions.d/wp/allocations.conf** contains the allocations for each task group. Each line should be <task group>:<time allocated in minutes>. In our example, it looks like below:

    $ cat ~/.todo.actions.d/wp/allocations.conf
    +office +project:90
    +office +learning:60
    +personal +problemsolving:90

The above says we want to allocate 90 minutes for "+office +project", 60 minutes for "+office +learning" and 90 minutes for "+personal +problemsolving".