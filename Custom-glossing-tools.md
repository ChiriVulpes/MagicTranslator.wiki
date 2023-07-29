By default glossing the original text is done by using jisho.org. You can use an external application, like [Didactical Enigma](https://github.com/DidacticalEnigma/DidacticalEnigma).

The external application will have the text passed as a command line argument, and it is expected it will write to the standard output in the following format:

```
[
    {
        "word": "でも",
        "definitions": [
            "but/however/though/nevertheless/still/yet/even so/also/as well",
            "even",
            "however/no matter how/even if/even though",
            "... or something",
            "(as 〜でも〜でも) either ... or .../neither ... nor ...",
            "(before an occupation, etc.) pseudo-/quack/in-name-only",
            "(before an occupation, etc.) for lack of anything better to do"
        ]
    },
    {
        "word": "ちょっと",
        "definitions": [
            "a little/a bit/slightly",
            "just a minute/for a moment/briefly",
            "somewhat/rather/fairly/pretty/quite",
            "(before a verb in negative form) (not) easily/(not) readily",
            "hey!/come on/excuse me"
        ]
    },
    {
        "word": "意外",
        "definitions": [
            "unexpected/surprising"
        ]
    }
]
```