Something I have discovered is that when I try to utilize the export as binary file the targetengine no longer works. 
Not sure as to why but it could be due to the # being ignored by the exporter.

However binary code works within a js file.

The first way is to use the eval function:

     #targetengine 'testEngine';
     var script = "@JSXBIN@ES@2.0@MyBbyBn0AFJAnASzDjXjJjOByBEjzGiXjJjOjEjPjXCfRBFeGjXjJjOjEjPjXftnftJBnASzE2XO2SW2LC2OFDyBndjDftJCnABXzHjPjOiDjMjJjDjLEfVBfyBNyBnAMCn0DzAFCCnfJDnABXEfEXzDjBjEjEGfEXGfVBfyBRBFeFjHjSjPjVjQffRBFeGjCjVjUjUjPjOffNyBnAMDbyBn0ACJEnAPjDfBtJFnAEjzFjBjMjFjSjUHfRBjDfff0DFCGnfJInAEXzEjTjIjPjXIfVBfyBnfACB40BiAD4B0AiAACAFByB";
     eval(script);
     alert("end");

The second way* is to use the app.doScript function:

     app.doScript(script, ScriptLanguage.javascript);

*I have not yet tried this yet but from the online wisdom is that the function **only** works in **Indesign**.


Additional links:
[https://stackoverflow.com/a/15097975](https://stackoverflow.com/a/15097975)
