# xAPI Lab Form

1. Go to https://adlnet.github.io/xapi-lab/.
2. Fill out the form
3. Get the statement from the Statement Editor box.

# Editor

1. Open a text editor.
2. Write the statement as JSON.

# Code (JavaScript)

1. Create a HTML page.
2. Embed these scripts:

   `<script type="text/javascript" src="../js/cryptojs_v3.1.2.js"></script>`
   `<script type="text/javascript" src="../js/xapiwrapper.min.js"></script>`

/define the xapi statement being sent from scratch
var statement = new ADL.XAPIStatement(
new ADL.XAPIStatement.Agent(ADL.XAPIWrapper.hash('mailto:guest@xlearnlab.com'), 'Guest'),
new ADL.XAPIStatement.Verb('http://adlnet.gov/expapi/verbs/launched', 'launched'),
new ADL.XAPIStatement.Activity('https://xapi.xlearnlab.com/demos/statementcreate.html', 'Demo')
);





