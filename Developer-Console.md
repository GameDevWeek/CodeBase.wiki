The Developer Console is an [Ingame Console](https://en.wikipedia.org/wiki/Console_%28video_game_CLI%29), through which you can view (and filter) [[Logs|Logging]], as well as enter commands and change variables.

## How to use the ingame console
* To toggle the console ingame, press F12.
* Enter `listcvars` to list all available console variables (cvars)
   * More options are available to filter the results ( enter `help listcvars` )
* Enter `listcmds` to list all commands
   * More options are available to filter the results ( enter `help listcmds` )
* Enter `help <command or cvar>` to get information on how to use a command or cvar.
* On cvars you can also just enter the cvar name without a value to get additional information.
* To use autocompletion, Enter at least one character and press tab.
   * Press tab again to cycle through options (if there are multiple)
   * Autocompletion is available for commands, cvars and their parameters/values.
   * To use Autocompletion on a parameter or cvar value, enter a space between the command/cvar and then press tab.
* Use mousewheel to scroll the log, or drag the log with your mouse/finger.
* Use up/down arrows to go through the history of your latest commands.
* press ctrl+tab to print usage for the entered command
* Press Page-Up or Page-Down to scroll to the top or the bottom of the log.

Any log you write with [[SL4J|Logging]] will be visible in this console.

* You can use log_filter to change what log levels will be hidden (use space to separate different log levels).
* log_height sets the percentage of the window height the console should use.

## How to create a new Command
### Simple Example
### Autocompletion
## How to create a new CVar
### CVar Types
### Simple Example

## Extending this code

The Base-Code does not need the Ingame-Console, so you could easily write a different interface for it using System.out and System.in or even a UI Library like Swing/JavaFX. This could be handy for dedicated servers.
