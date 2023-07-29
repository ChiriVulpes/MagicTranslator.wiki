Once you have a OCR tool configured under the App Settings, you can select a part of a page to attempt to OCR the bubble.

![creating-capture](https://github.com/ChiriVulpes/MagicTranslator/assets/3199994/f5672c2e-f5b1-4eaa-9b46-34d6ecafb2c7)

Once OCR is done, you can edit the text to fix mistakes done by the tool.

You can click on the "Gloss" button in order to break down the sentence and look up individual words.

![note-post-glossing](https://github.com/ChiriVulpes/MagicTranslator/assets/3199994/ebdfa323-25e4-44e4-a56f-05b719200131)

These notes are added under the "Gloss" section of the capture, which then you can edit for them to be applicable to the context these words are used in.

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