## Requisites

This package uses the [Clojure command line tool](https://clojure.org/guides/getting_started), so you need to install it for your operating system.

## Emacs + CIDER

The latest version of [CIDER](https://cider.mx/) works without any issue to launch a Clojure REPL. Just use the usual `cider-jack-in` command that is usually associated with the shortcut `C-c M-j`

## Visual Studio Code + Calva

The latest version of the [Calva extension](https://marketplace.visualstudio.com/items?itemName=betterthantomorrow.calva) works nicely to launch a Clojure REPL. After installing the extension, use the following shortcut to jack-in: `Ctrl-Alt-c` then `Ctrl-Alt-j`

* To load the file currently being edited in the REPL, press `Ctrl-Alt-c` followed by `Enter`
* To run the tests in the current file being edited, press `Ctrl-Alt-c` followed by `t`
  * You can also move to the line that contains the expression `(t/run-tests)` and press `Ctrl-Alt-c` followed by `e` to evaluate the expression, which will run the tests and return a map with the results

### Windows workaround

The current version of Calva expects a version of the CLI tools for windows that is associated to this ticket on Clojure's JIRA: https://clojure.atlassian.net/browse/TDEPS-67 ... the problem is that the alpha tools recommended for Windows on the [Clojure website guide](https://clojure.org/guides/getting_started#_installation_on_windows) point to a totally different set of command line tools. You will see the error described in https://github.com/BetterThanTomorrow/calva/issues/205

I ran into this issue recently and found that Calva was able to connect to a REPL started with Powershell with the following workaround:

* Install the new Clojure command line tool as described on the [Clojure Github wiki](https://github.com/clojure/tools.deps.alpha/wiki/clj-on-Windows). I used the first option (that uses a Powershell module in the Documents folder) but has the advantage of not requiring admin privileges.
* Open the terminal pane in VSCode. If your shell is not powershell, start Powershell with `powershell.exe`.
* In the Powershell prompt, run the following ([reference here](https://github.com/clojure/tools.deps.alpha/wiki/clj-on-Windows#escaping-quotes)):

```
clj -Sdeps '{:deps {nrepl {:mvn/version ""0.6.0""} cider/cider-nrepl {:mvn/version ""0.21.1""}}}'  -m nrepl.cmdline --middleware "[cider.nrepl/cider-middleware]"
```

Once the nREPL server starts, you can use `Ctrl-Shift-P` to bring the Command Palette and select *Calva: Connect to a running REPL server*, and then select if you want any CLJS support (I'm editing a CLJC file) or not, then the port is pre-filled with the right value and boom, we're connected.