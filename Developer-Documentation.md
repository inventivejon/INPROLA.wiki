# Catalyst
For the first layer of natural language we need a natural language processing framework.
After some research a first approach with catalyst seems interesting. Catalyst uses MIT License so it should be compatible to our license.
A first test with catalyst produces correct token reporting for the language english. It seems to take some time to load the pretrained model but that is only a problem for debugging. Maybe splitting the NLP into a separate application running in background could help here.

# SQLite (SQL-Database) and LiteDB (NoSQL-Database)
Most NLP approaches are based on statistical information about large texts. This is not relevant for us. We want to explicitely understand the sentence someone is writing. I know this is utopic due to the open world fact. But if we would build an interactive system that can ask questions to the developer until all context parts are clear... Maybe this could be a way. Still it is very difficult and maybe it leads nowhere. But it is worth a try.
In order to store all information from the context an sql and nosql database could be necessary. For now we will not care about distributed learning and therefore only create those databases as local files.

# The input file
We will simply use a txt file for now. We will care about reading it as argument later and simply always read the same file. Therefore we will put the file as const string into the code.

# The output file
Just to complete the pipeline we will let the program create a dummy c#-class.

# Generating for specific languages
One approach could be the ANTL program. This way we could base on the BNF or an equivalent and only need to create some kind of general parsing language we always generate too. Those tools would then take care about generating it correctly to the selected language.
On the other side it could be very interesting to control the exact code output since this way we can create better technical simpacity out on our knowledge base.