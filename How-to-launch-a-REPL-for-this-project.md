## Requisites

![dfuenzalida](https://projecteuler.net/profile/dfuenzalida.png) ![dfuenzalida](https://projecteuler.net/profile/dfuenzalida.png)

This package uses the [Clojure command line tool](https://clojure.org/guides/getting_started), so you need to install it for your operating system.

## Emacs + CIDER

The latest version of [CIDER](https://cider.mx/) works without any issue to launch a Clojure REPL. Just use the usual `cider-jack-in` command that is usually associated with the shortcut `C-c M-j`

## Visual Studio Code + Calva

The latest version of the [Calva extension](https://marketplace.visualstudio.com/items?itemName=betterthantomorrow.calva) works nicely to launch a Clojure REPL. After installing the extension, use the following shortcut to jack-in: `Ctrl-Alt-c` then `Ctrl-Alt-j`

* To load the file currently being edited in the REPL, press `Ctrl-Alt-c` followed by `Enter`
* To run the tests in the current file being edited, press `Ctrl-Alt-c` followed by `t`
  * You can also move to the line that contains the expression `(t/run-tests)` and press `Ctrl-Alt-c` followed by `e` to evaluate the expression, which will run the tests and return a map with the results