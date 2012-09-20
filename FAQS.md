### How does it work?
Read the [readme](/kingOburgers/maven-helper-script).

***
### What command line interfaces does the script work in?

I've tested the script in the Windows Command Prompt, Git Bash, and Cygwin.

Like all Ruby gems being executed in Cygwin, this one needs some [love](wiki/Cygwin-Usage-Faqs).

If you're having trouble with a particular interface, submit an issue. I'll try and take a look. 
***
### What other stuff can I do with it?
**Reactor Poms:**
If you've got a reactor pom, you can dump an m.yml file in the same directory as the pom, and set up mappings for the modules. For example, your pom could look like this.

    <modules>
        <module>../one</module>
        <module>../two</module>
    </modules>

You can then create an m.yml file that looks like:

    modules:
      1: ../one
      2: ../two
    commands:
      c: clean
      i: install
      cd: clean deploy
    arguments:
      - -ff

Just keep in mind that you need to be in the same directory or a sub directory of the reactor. You won't be able to execute the commands from an adjacent directory. You can get around this in bash by creating an alias to the reactor directory (ex: alias r=c:/reactor) and then chaining commands together (ex: r && m ci 1).

**Other Ideas?:** If you think of something else, let me know and I'll share it.



