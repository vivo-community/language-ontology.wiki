# Domain

The Language Ontology represents the languages of the world based on ISO-639, and language capabilities based on the Common European Framework of References for Languages.

# Competency Questions

The Language Ontology represents assertions about languages.  In typical usage, other entities (works, people, organizations, processes) are used.  These are represented in other ontologies.

1. Who speaks chinese (has any language capability in chinese) at my institution?
1. Who can serve as a translator for arabic? (has high language capability in arabic)
1. How many languages are spoken by the faculty of my university?
1. Which works of mine have been translated into what languages?
1. How many books does the library have in Farsi?
1. Who translated this work into french?

# Consequences and Observations

1. The Language Ontology is BFO-based and complies with OBO principles.  It is intended for use with other such ontologies.
1. Instances of languages represent the languages used by people and in works.
1. The english language of a translation of Tolstoy is not the english language of a modernized version of a Shakespeare play.  Each is an instance of the class English.  We can ask "which works are in english?" and both works would be found.
1. Each language of a person is an instance.  We can add properties to it.  We can say the instance is the output of a process of language acquisition.
1. Users can create a single instance of a language as a member of its class and assert that works and people have a relation to the single instance.  This usage precludes adding person or work specific properties to the instance.  This representation does not preclude data sharing with others representing specific instances.  We can continue to find works and people by asking whether the instance is a member of a common class.