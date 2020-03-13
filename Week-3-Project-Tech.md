# Feedback code van eerste statische prototype
* Hou de zoek functie simpel voor een eerste hobby voorkeuren en gebruik daarna filters op de resultaten pagina.
* Gebruik Checkboxes voor de hobby keuzes in plaats van invoer velden, dat is makkelijker voor later met de database.
* Categorieen van hobby's kun je met progressive disclosure.
* Maak een vaste lijst van hobby's waar gebruikers uit kunnen kiezen.
* Geef aan waar je progressive enhancement gebruikt en hoe het de ervaring dus verrijkt.

# Linters onderzoek
van eslint.org
Linters like JSLint or JSHint can detect potential bugs, as well as code that is difficult to maintain. Since linters are automated tools running them doesn't require manual work once they've been set up.

van performance.com
Linting is the automated checking of your source code for programmatic and stylistic errors. This is done by using a lint tool (otherwise known as linter). A lint tool is a basic static code analyzer.

van cran.r-project.org
Lastly build a Lint object which describes the issue. See ?Lint for a description of the arguments.
Voorbeeld
```js
#' @describeIn linters checks that '<-' is always used for assignment
#' @export
assignment_linter <- function(source_file) {
  lapply(ids_with_token(source_file, "EQ_ASSIGN"),
    function(id) {
      parsed <- source_file$parsed_content[id, ]
      Lint(
        filename = source_file$filename,
        line_number = parsed$line1,
        column_number = parsed$col1,
        type = "style",
        message = "Use <-, not =, for assignment.",
        line = source_file$lines[parsed$line1],
        linter = "assignment_linter"
        )
    })
}
```