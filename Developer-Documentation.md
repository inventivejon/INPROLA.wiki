# Catalyst
For the first layer of natural language we need a natural language processing framework.
After some research a first approach with catalyst seems interesting. Catalyst uses MIT License so it should be compatible to our license.
A first test with catalyst produces correct token reporting for the language english. It seems to take some time to load the pretrained model but that is only a problem for debugging. Maybe splitting the NLP into a separate application running in background could help here.

# SQLite
Most NLP approached based on statistical information about large texts. This is not relevant for us. We want to explicitely understand the sentence someone is writing. I know this is an utopie due to the open world fact. But if we would build an interactive development system that would tell questions to the developer until all context parts are clear... Maybe this could be a way. We could try 