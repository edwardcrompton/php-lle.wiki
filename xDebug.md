xDebug is configured in the Sail and configuration is included in the codebase for for VSCodium at `.vscode/launch.json`.

1. Run Sail: `sail up -d`
2. Set a break point in VSCodium
3. In the browser enable debugging via the [xdebug plugin](https://addons.mozilla.org/en-US/firefox/addon/xdebug-helper-for-firefox/)
4. Start listening for a connection in VSCodium by pressing F5.
5. Navigate to the page in the browser that will trigger the breakpoint you set.