_Let me start by saying that I use Cygwin at work and home, and for the most part, I like it. Now, on to the good stuff..._

If you've made it through the headache of installing a gem in Cygwin, you're close. 

Odds are, if you're running the Maven helper script in Cygwin, you're probably see something like this:

`<Ruby Install Directory>\bin\ruby.exe: No such file or directory -- /cygdrive/<Ruby Install Directory>/bin/m (LoadError)`

So why is it happening? In short, Ruby and Cygwin don't play nicely together. Cygwin's paths screw with your ability to execute the ruby gem files on your Path. But there is good news. You can trick the system.

There is a lot of documentation on getting the `gem install <some gem name>` command working with Cygwin. Google for it if you've got questions. That fix applies here as well.

In your ".bash_profile" or ".bash_login" script, you can add the following:

`alias m=m.bat` 

but this can screw around with any other shells that are using the same login script and working fine (ahem... git bash). If you are concerned about this, try:

case `uname` in *CYGWIN*)
#
alias gem=gem.bat
alias rake=rake.bat
alias irb=irb.bat
alias m=m.bat
#
esac

### Why did that change fix the problem?

When you install a gem, a corresponding ".bat" file is created for the executable files in your script. In the case of the Maven Helper Script, a special "m" file is created and put on your path in order for the script to work. If you don't believe me, crack open your Ruby Install Directory's bin folder and check it out. 

Right next to the "m" file, you will  see the "m.bat" file that was automatically generated when you installed the gem. With the change above, when you execute the m command for the Maven Helper Script, you'll hit the "m.bat" file, instead of the "m" file. This will also take care of making sure that Windows file paths are used by the script instead of the Cygwin file paths.