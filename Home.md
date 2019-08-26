Welcome to the INPROLA wiki!

# What is the purpose of Inprola? Why would someone need this?
Do you know the situation when you get a project from a different team and check on it and then realize they use a programming language you think is not the best for the project or you simply don't like? Have you ever wanted to use a specific API but it is not available for the language you need? What do you do in those cases? Porting, Wrapping? So in case of porting code from one language to another, what is it you actually move and rewrite in the new language?
Wouldn't it be easier to have this separately developed in the first place and then only generated for a specific language? Thats what this is about.
Now you can talk about the fact that this is what declarative programming is for. Yes it is surely a big part of it. But this is more. I think this is actually pointing more to some kind of intentional programming. And it is a generative programming language since its output would be another programming language.

That is the basic idea. And for now it is very much soft and changeable. Contribute and discuss if you want to :)

# Implementation and declaration Layer
One constraint should be that one can do custom changes on every layer of declaration and implementation.

The highest level of declaration will be in a non formal subset of english natural language. The goal would be to be able to program on this level without touching deeper levels. This could be extended to a requirement based non formal language approach over time.

On the second level of declaration the not formal language is transformed into simple sentences with clear structure and Verbs and Nouns that have a meaning to the system.

# The meaning to the system
In order to link Verbs and Nouns and similar to a meaning we need a database. To fill the database with meaningfull data we need to teach the system. This will be done in an interactive way by the users.

# All layers:

-- Declarative Layers --
***
0. In a separate file the language with the version of the language that should be used will be declared.
1. Natural language (only english)
2. Semi formal natural language
3. Meaningfull syntax with added attributes. Maybe a JSON based Format could be a could basement.

-- Imperative Layers --
***
4. Below every declarative part the imperative needed libraries and the imperative code will be shown.
5. SW-Architecture level
6. SW-Detail Design level
7. No declarative components any more. This is the pure code level