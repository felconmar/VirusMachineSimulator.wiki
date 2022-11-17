Welcome to the VirusMachineSimulator wiki!
===========================================
The objective of this project is to provide an interactive way of executing virus machine problems with ease. 

This project was part of my end-of-degree thesis. My objective is to improve it and add new features in order to make it more useful. 


# Installation of the simulator

It is recommended to use a virtual Python environment. By doing so, we will not have our own simulator packages in the main Python directory. Here is a link to the Python virtual environment documentation, [Python virtual environment documentation](https://docs.python.org/es/3/tutorial/venv.html).



## Installation on Ubuntu

With the virtual environment activated, and while inside the main project directory, the following command must be executed: 
```shell
pip install -r requirements-ubuntu.txt
```
This requirements file is the one that contains all the packages that can be installed automatically. 

Now we have to install the Kivy add-on called Garden. This is done by installing the plugin inside the virtual environment we are using. The installation is done with the following command: 
```shell
python3 "$VIRTUAL_ENV/bin/garden" install matplotlib -kivy
```

In this way, a kind of backend with additional add-ons for Kivy. All this is configured in the virtual environment.

To install Graphviz we will use the following command:
```shell
sudo apt-get install graphviz graphviz graphviz-dev -y
``` 
Finally, we will install pygraphviz using the command: 
```shell
pip install pygraphviz
``` 
The simulator is now configured.


# Usage

The execution can be done in 3 ways. Creating the problem in a Python file, loading the problem from a JSON file and from the graphical interface. 

## Python file

For this execution we have to copy the file "add_problem_template.py" which is located in the "templates" directory. We have to copy this file to the main directory of the project. We will modify the hosts, the instructions and the edges to adapt it to our problem. By default, the script, besides showing the solution, generates the dump in JSON format of the problem and displays it on the screen. To run it, from the main directory, open a terminal and enter the following command: 
```shell 
python3 -m filename
```
Where "filename" will be the name we have given to the modified template file.

![Execution of the python file from the terminal](python_terminal_exec.png)

## JSON file

For this mode we proceed in a similar way. With the difference that we will have to copy a JSON file template. Some of these are located in the "json/in" directory. We can copy one of these templates and edit it to suit our problem. As for the previous run, we copy the template from the "templates" directory. This time we only need the last 4 lines, so we can delete the rest and modify line 6 to include the location where our new JSON template is located. It should look something like this.

![JSON problem example](json_exec_terminal.png)

For the execution we proceed in the same way as in the previous occasion. With the command
```shell
python3 -m filename
```

## Graphical interface

To run the simulator with UI we will use the following command from the main project directory: 
```shell 
python3 -m VirusMachineSimulator
```

![figure](ui_1.png)

On the left side of the interface we have the file selector. 

![figure](ui_2.png).


Once we select the problem, we can see to the right the graph representing the structure of the chosen Virus Machine. Below is the name of the file and further down we have the execute problem button.

![figure](ui_3.png)


By pressing the "RUN" button, we will get the results.

# Structure

## Object guide

* Hosts: they have an id and a weight.

     `h1 = Host("h1", 5)`.


* Instructions: they have an id, first host, condition, second host and channels that are opened when the instruction is fulfilled.

    `i1 = Instruction("i1", "h1", "bigger than", "h2", ["ch1"])`.

    The currently supported conditions are as follows:

    - Not empty
    - Empty
    - Bigger than
    - Smaller than
    - Equals
    - Not equals
    

* Channels: they have an id, the id of the source host and the id of the destination host and a weight. 

    `ch1 = Channel("ch1", "h1", "h0", 1)`.