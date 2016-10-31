# Weekly planner addon

## Overview

This is an addon for [todo.txt written by ginatrapani](https://github.com/ginatrapani/todo.txt-cli). This addon helps to create a weekly planner using the existing infrastructure in todo.txt.

The basic idea of this planning mechanism is as follows:

1. Before a week begins we dedicate a certain of time for each task groups. For example, I want to spend 30 hours on projects, 5 hours of learning, 5 hours on problem solving and 5 hours on my personal projects. 
2. As the week progresses, we finish off the task in various task groups.
3. This todo addon helps to track the current status of every task group against the allocated time and helps to suggest tasks so as to fill up the allocated time for the task group. It finds out the actual time taken for each task completed, and shows how many more tasks need to completed the fill up the allocated time.

Two important points to note:

1. Week begins on a Sunday.
2. All estimates and actual time in allocations.conf file, todo.txt file and done.txt file are in minutes.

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

The file **~/.todo.actions.d/wp/allocations.conf** contains the allocations for each task group. This file needs to be filled up manually. Each line should be "task group":"time allocated in minutes". In our example, it looks like below:

    $ cat ~/.todo.actions.d/wp/allocations.conf
    +office +project:180
    +office +learning:90
    +personal +problemsolving:90

The above says we want to allocate 90 minutes for "+office +project", 60 minutes for "+office +learning" and 90 minutes for "+personal +problemsolving".

The allocated time can be seen by using **todo.sh wp alloc** command.

    $ todo.sh wp alloc
    +office +learning:90 mins (1.5 hrs)
    +office +project:180 mins (3.0 hrs)
    +personal +problemsolving:90 mins (1.5 hrs)

### Seeing what's left for the week

Now that we have allocations for the week, and each task have estimates, the addon can now suggest what needs to be completed for the week to complete allocated time. Prioritize the tasks and the addon can suggest tasks according to task priorities. Let's suppose the tasks look like below after assigning priorities:

    01 (A) design X +office +project est:45
    04 (A) design Y +office +project est:90
    08 (A) learn Q +office +learning est:30
    10 (A) solve L +personal +problemsolving est:45
    11 (A) solve M +personal +problemsolving est:45
    09 (B) learn R +office +learning est:30
    12 (B) solve N +personal +problemsolving est:45
    13 (B) solve O +personal +problemsolving est:45
    02 (B) write code for X +office +project est:30
    03 (B) write test cases for X +office +project est:30
    07 (C) learn P +office +learning est:30
    05 (C) write code for Y +office +project est:120
    06 (C) write test cases for Y +office +project est:120

Now **todo.sh wp ls** command can suggest tasks to be completed for this week:

    $ todo.sh wp ls
    +office +project
    1 (A) design X +office +project est:45
    4 (A) design Y +office +project est:90
    2 (B) write code for X +office +project est:30
    
    +office +learning
    8 (A) learn Q +office +learning est:30
    9 (B) learn R +office +learning est:30
    7 (C) learn P +office +learning est:30
    
    +personal +problemsolving
    10 (A) solve L +personal +problemsolving est:45
    11 (A) solve M +personal +problemsolving est:45

**ls** command can be run on each individual task group as well.

    $ todo.sh wp ls "+office +project"
    +office +project
    1 (A) design X +office +project est:45
    4 (A) design Y +office +project est:90
    2 (B) write code for X +office +project est:30

### Completing the task

Our estimates might not be correct and each task might take more time or less time. This can be accommodated into the tool by providing the correct amount of time taken for each task after it is done. The actual time taken for the task is recorded using the **min:** tag. A completed task in done.txt should look like below

    x 2016-10-31 design X +office +project est:45 min:60

This says that the task had estimate of 45 mins, but actually took 60 mins. This actual time is later taken into account while showing the tasks left, instead of taking the estimate.

The actual time taken can be either filled in manually while completing the task OR you can use the [donow addon](https://github.com/ginatrapani/todo.txt-cli/wiki/Todo.sh-Add-on-Directory#donow--activity-time-tracker). 

**donow** addon lets you start the task by doing **todo.sh donow <task num>** and then stop it when you are done with the task. The time taken is recorded in the task with **min:** tag and this can be repeated any number of times. I personally prefer the donow addon to track the actual time. The **donow** addon works like below:

    $ t donow 1
    Working on: (A) design X +office +project est:45

As time passes, the **donow** addon tracks the time

    $ t donow 76
    Working on: (A) design X +office +project est:45
    [Working on: (A) design X +office +project est:45] 75 minute(s) passed

When we are done with the task, we need to stop the process by pressing Ctrl-C

    $ t donow 1
    Working on: (A) design X +office +project est:45
    [(A) design X +office +project est:45] 75 minute(s) passed^C
    1 (A) design X +office +project est:45 min:75
    $

The actual time taken is recorded in the task now.

    $ t wp ls "+office +project"
    +office +project
    1 (A) design X +office +project est:45 min:75
    4 (A) design Y +office +project est:90
    2 (B) write code for X +office +project est:30

When you are done with the task, just complete it using the **do** command.

    $ t do 1
    1 x 2016-10-31 design X +office +project est:45 min:75
    TODO: 1 marked as done.
    x 2016-10-31 design X +office +project est:45 min:75
    TODO: todo.txt archived.

If the task does not contain a **min:** tag, then the estimate from **est:** tag is taken for calculations.

### Tracking the current status

Once the task is completed, running the **todo.sh wp ls** command, uses the actual taken time for the completed tasks and updates its suggestion based on it. In our example, even though initially it showed 3 tasks can be completed in this week, since the first task overshooted its estimate, it will show only one task now.

    $ t wp ls "+office +project"
    +office +project
    3 (A) design Y +office +project est:90

### Tracking the progress of the week

There are two commands to show the progress of the week. One is **summary** and other is **graph**.

**summary** displays the time allocated, time completed, time left and total estimate time of all pending tasks for each task group.

    $ todo.sh wp summary
    +office +learning
    Total time allocated: 90 mins (1.5 hrs)
    Total time spent: 0 mins (0.0 hrs)
    Total time left: 90 mins (1.5 hrs)
    Total time for which tasks available: 90 mins (1.5 hrs)
    Percent complete: 0.0%
    +office +project
    Total time allocated: 180 mins (3.0 hrs)
    Total time spent: 75 mins (1.2 hrs)
    Total time left: 105 mins (1.8 hrs)
    Total time for which tasks available: 390 mins (6.5 hrs)
    Percent complete: 41.7%
    +personal +problemsolving
    Total time allocated: 90 mins (1.5 hrs)
    Total time spent: 0 mins (0.0 hrs)
    Total time left: 90 mins (1.5 hrs)
    Total time for which tasks available: 180 mins (3.0 hrs)
    Percent complete: 0.0%

**summary** can be run individually on a task group as well.

    $ todo.sh wp summary "+office +project"
    +office +project
    Total time allocated: 180 mins (3.0 hrs)
    Total time spent: 75 mins (1.2 hrs)
    Total time left: 105 mins (1.8 hrs)
    Total time for which tasks available: 390 mins (6.5 hrs)
    Percent complete: 41.7%

**graph** displays the progress in a graph for an easy visualization of the current progress.

    $ todo.sh wp graph
    +office +learning
     0 mins (0.0 hrs)
    ======================================= 90 mins (1.5 hrs)
    
    +office +project
    ================================ 75 mins (1.2 hrs)
    =============================================================================== 180 mins (3.0 hrs)
    
    +personal +problemsolving
     0 mins (0.0 hrs)
    ======================================= 90 mins (1.5 hrs)