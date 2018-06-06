## Running the SunnyLang interpreter.

The interpreter for SunnyLang is already compiled into an executable file, so you shouldn't need much to get it running. 

1. Head over to [this page](https://github.com/evanmarcey/SunnyLang/tree/master/Release) in the GitHub repo, and download Sunny.exe
2. Then go back to the [main page](https://github.com/evanmarcey/SunnyLang) and download cmds.csv. This is the list of all the commands SunnyLang will accept. You need to make sure these are in the same folder!
3. Open up a text editor and start writing! Check out [this page](https://github.com/evanmarcey/SunnyLang/wiki/Examples) for ideas, or look to the [syntax overview](https://github.com/evanmarcey/SunnyLang/wiki/Syntax) and [command list](https://github.com/evanmarcey/SunnyLang/wiki/Complete-List-of-Keywords) to write your own.
4. Once you've finished, open up your command line and execute:
```
Sunny.exe {your file}
```
5. Your results should display in the command line interface!

## Making changes to the SunnyLang interpreter.

1. The SunnyLang interpreter is written in C, so you'll need an environment set up to work in C.
    
    1.1 This includes an IDE (like [Visual Studio](https://www.visualstudio.com/) or [Eclipse](https://www.eclipse.org/oxygen/)).
    
    1.2 As well as compiler (like [MinGW](http://mingw.org/)).
2. Once you have your environment set up, clone the [GitHub repo](https://github.com/evanmarcey/SunnyLang) and get coding!