# Commands

The KaX Terminal has a big list of commands, to use KaX Terminal you will need to know a few commands to start with.

For instance, these are the commands that are always needed to run KaX Terminal properly:
1. exit - Closes the Terminal
2. version - Shows the version of KaX Terminal
3. reload - Reloads the terminal if something is not working
4. credits - Shows the credits of the developers

These are not all commands, there are plenty of other commands that KaX Terminal has available. If you want to see all the commands, you will need to head to the [README.md](https://github.com/D3stinyDev/KaX-Terminal?tab=readme-ov-file#command-list) file.

# Shortcuts

KaX Terminal offers a few shortcuts, these can be useful to operate inside KaX Terminal, here are a few shortcuts:
1. CTRL + R - Reloads the terminal
2. Arrow Up / Arrow Down - Switch between previous executed commands

# Modifying KaX Terminal

Of course, we want our community to show what they would imagine how KaX Terminal should look like, if you have knowledge with the programming language python then you can modify the KaX Terminal by maybe adding some custom modules or even customize KaX Terminal how you want. But make sure to tell us more about your custom KaX Terminal so we could maybe use it as an example for future updates!

# Learning Python

We want our community to create custom modules that we can use as an example for future official modules, if you learn Python then we can work together and create wonderful custom modules.

Getting started with learning Python is a little hard, which means that you may want to watch tiny YouTube tutorials and try to create your own modules, but before that you first want to know why you need to learn Python now, [NetworkChuck](https://www.youtube.com/@NetworkChuck) has a video about why you need to learn Python, you can find it here: [you need to learn Python RIGHT NOW!! // EP 1](https://www.youtube.com/watch?v=mRMmlo_Uqcs)

Here are a few YouTube Tutorials:

1. [Python for Beginners - Learn Python in 1 Hour](https://www.youtube.com/watch?v=kqtD5dpn9C8)
2. [Python full course for free](https://youtu.be/XKHEtdqhLK8)

# Creating Custom Modules

It's a little complicated to create custom modules, but KaX Terminal loads specific code locally, for example to change the background color and the command input bar this code is needed:
```python
def modify_terminal(terminal):
    terminal.terminal_display.configure(bg="darkblue") # This will change the background color
    terminal.command_entry.configure(bg="darkblue") # This will change the color of the command input bar
    terminal.terminal_display.insert("end", "Module loaded: Background color has been set\n") # This will show a text in the KaX Terminal Display Output (KAX-DOP)
```

You may need to learn more about creating custom modules, even I as the founder and main developer of the KaX Project struggle sometimes to create modules.