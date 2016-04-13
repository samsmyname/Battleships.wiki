Coding Standards in C# for Battleships:

###Camel Case###
Writing compound words or phrases such that each word or abbreviation begins with a capital letter.

Identifier types that must follow this convention:
* Local Variable
* Parameter

###Pascal Case###
Similar to Camel Case but the first letter __must__ be uppercase.

Identifier types that must follow this convention:
* Class
* Attribute Class
* Exception Class
* Enumeration type
* Event
* Interface
* Method
* Namespace
* Private Instance Field
* Property
* Public Instance Field
* Protected Instance Field

###All Uppercase###

Identifier types that must follow this convention:
* Constant


###Appropriate Naming conventions including:

**Word Choice**
* Do not use names that require case sensitivity to be distinguished.
* Avoid using class names that duplicate heavily used namespaces such as the System, Collections, Forms, IO namespaces.
* Avoid using abbreviations in identifiers. Example: UI should be UserInterface.

**Namespaces**
* Namespaces are generally named using company name followed by product or technology name, for example Microsoft.Office.
* Do prefix namespaces with your company name or student id (use S123456)
* Do use Pascal Case and separate logical components using periods for example Murray.Services.CatalogueServices.
* Do use plural namespace names where appropriate. Example: System.Collections for plural use vs.System.Collections.Generic
* Do not have namespaces and classes with the same name

**Classes**
* Do use nouns or noun phrases
* Avoid using abbreviations
* Do not use any prefixes
* Do not use underscores

**Interfaces**
* Do use nouns, noun phrases, or adjectives describing behaviour
* Avoid using abbreviations
* Do prefix with the letter I
* Do not use underscores
* Do name standard implementation classes and interfaces similarly, for example IComponent and Component.

**Enumerations**
* Avoid using abbreviations
* Do not use Enum, or any other, suffix
* Do use singular names
* Do use plural name for bit fields
* Do' use the Flags attribute if the numeric values are meant to be ORed together
* Do not use enumerations for open sets such as product version, etc.

**Static Members**
* Do name static members with noun, noun phrases, or abbreviations for nouns.
* Do not use any prefixes

**Parameters**
* Do use descriptive names such that the parameter's name and type clearly identify its purpose
* Do not use prefixes

**Methods**
* Do use verbs or verb phrases
* Do not use get and set methods, use properties

**Properties**
* Do use nouns or noun phrases
* Do consider using the same name as the property type where appropriate, eg. Color property of type Color enumeration
* Do use indexers to access elements within a container

**Events**
* Do consider naming events with a verb
* Do use a EventHandler suffix for delegates used for event handling
* Do use two parameters named sender and e. The sender is an object that references the object that raised the event. The e parameter contains additional event argument information.
* Do use a EventArgs suffix for event argument classes such as MouseEventArgs.