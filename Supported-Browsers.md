# Geckodriver (firefox)

This framework uses the `geckodriver` package, by default it will use the latest geckodriver. Use `npm install geckodriver --GECKODRIVER_VERSION=<specific-version>` if you want to install an specific version. For more info take a look at [geckodriver](https://www.npmjs.com/package/geckodriver/)

# Chromedriver

This framework uses the `chromedriver` package, by default it will use the latest chromedriver. Use `npm install chromedriver --detect_chromedriver_version` if you want to detect and install the version of chrome that you have. For more info take a look at [chromedriver](https://www.npmjs.com/package/). Set an environment variable `BROWSER` to `chrome`.

# usage

- Linux:

```cmd
export BROWSER=chrome
```

- Windows:

```cmd
set BROWSER=chrome
```

- .env file:

```text
BROWSER=chrome
```