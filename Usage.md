The Language Ontology can be used to indicate the language capabilities of people and organizations, and the languages of works.

# Language Capabilities of People

We want to be able to assert "Jane speaks english" or "Mike speaks very little spanish."  There are three elements to such asstertions -- the person whose capability we are describing, the capability they have (proficient, basic, etc) and the language of the capability.  

The capabilities of individuals to speak languages are "dispositions" in the Basic Formal Ontology.  The dispositions used in the Language Ontology are from the Common European Framework of Reference for Languages (CEFR).

The languages are classes in the Language Ontology.  Individuals of these classes are the languages spoken by individuals.  The english Jane speaks is not the same entity as the language Mike speaks.  They are both individuals of the class English.

The ontological assertions connecting a person to a capability with respect to a language are shown in figure 1 below.

![*Figure 1.  Asserting a person has a capability with respect to a language*](https://github.com/mconlon17/language-ontology/blob/master/src/images/Language%20Disposition.png)

In triples, we would say:

     x a Person
     y a Language_Capability
     z a Language
     x has_disposition y
     y concretizes z

# Language Capabilities of Organizations

Organizations may have dispositions that are Langauge Capabilities, just as people do.  In Figure 1, `foaf:Person` can be replaced with `foaf:Organization`.

# Languages of Works

Works are the outputs of processes.  In such cases we can represent the language of the work as an instance of Language (the english of Shakespeare is not the english of a translation of Tolstoy), and the work is the output of a process.  There may be many processes involved in the creation of a work, representing these is beyond the domain of the Language Ontology.  See Figure 2 below.

![*Figure 2.  Asserting a person has a capability with respect to a language*](https://github.com/mconlon17/language-ontology/blob/master/src/images/Language%20in%20Work.png)

In triples:

    x a Document
    y a Process
    z a Language
    x output_of Process
    Process has_participant Language


