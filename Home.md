Current experiment data storage techniques use a mix of written journals and electronic spreadsheet software to record needed information about experiments.  Such techniques can introduce data corruption through means such as poor backup techniques, multiple users tying to access the same spreadsheet, or lost hand written information.  Data duplication, having the same information multiple times, can increase the complexity of derived formulas and cause data integrity errors when only some of the rows have changed. The Experiment Database System(EDS) is an attempt to reduce these issues.

The EDS uses a Postgres Database backend housed on a Windows 2012 Server and user interface written primarily in C# that is installed on client machines.  The UI is designed to enhance the usability of the database while reducing the stress and time needed to transform raw data into meaningful information.  Security is validated using a username/password combination.  RStudio, an IDE for the R statistical language, is provided as a convenient way to process the data.  Currently, RStudio can interact with the Postgres database to retrieve needed data sets, as well as run basic commands directly from the UI.

Other features for the EDS include functionality to import documents, pictures, and presentations to store in the database.  This allows for storage of historical documentation and reduces time needed to find background information that was used for experiments.  Such historical documentation should help to increase the accuracy of future studies, to include budgeting, man power and material requirements while reducing the amount of time spent recreating answers to already discovered issues. All information stored in the database can be exported as needed.

Future enhancements are planned to increase the functionality of the client UI, as well as to develop a web interface that mimics current functionality.

### Getting Started



