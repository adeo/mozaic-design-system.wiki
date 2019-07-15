Plop is a simple generator. 

We use it to save bootstrapping time when creating new pattern. 

### To use it, simply type in your terminal 

`npx plop pattern`

then the CLI will ask you 3 questions : 

- the pattern name : use a Capital first letter and no spaces
- the pattern path : from the `src/pages` directory with no `/`at the end (ex: Foundations/Layout)
- the pattern order : require an integer for the main menu ex: 4


at the end of the process given the 3 following provided arguments : `Accordion`, `Foundations/Layout`, `2` 

Plop will generate the required `usage`, `code`, `design`, `specs` tabs with helping markdown content.

Plop will also generate a basic preview. 

They will all live under the `src/pages/Foundations/Layout/Accordion` directory. 