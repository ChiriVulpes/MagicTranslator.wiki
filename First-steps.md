The program starts up with this

![first-run](https://github.com/ChiriVulpes/MagicTranslator/assets/3199994/ef592944-4975-4c0e-a4ee-98234a943828)

You can add a new project by clicking the "Add project" option, which allows you to select the directory where the files are located.
Once you've added the project, you can select it and adapt it to the file structure you have.

![added-project](https://github.com/ChiriVulpes/MagicTranslator/assets/3199994/34156efb-3176-492a-8b6c-891811aaf1a0)

![project-first-run](https://github.com/ChiriVulpes/MagicTranslator/assets/3199994/81fb2465-1271-47d6-82ce-59584878939a)

Select the "Project settings" option.

![project-window](https://github.com/ChiriVulpes/MagicTranslator/assets/3199994/6c89b4d0-2a16-4472-ac2d-f463f15bb6fe)

The default file structure assumes you have files in the following layout:

```
main directory
|
----vol01
|   |
|   ----ch001
|   |   |
|   |   ---- raw
|   |        |
|   |        ----000.png
|   |        ----001.png
|   |        ----002.png
|   ----ch002
|   |   |
|   |   ---- raw
|   |        |
|   |        ----000.png
|   |        ----001.png
|   |        ----002.png
|   ----ch003
|   |   |
|   |   ---- raw
|   |        |
|   |        ----000.png
|   |        ----001.png
|   |        ----002.png
----vol02
|   |
|   ----ch004
|   |   |
|   |   ---- raw
|   |        |
|   |        ----000.png
|   |        ----001.png
|   |        ----002.png
|   ----ch005
|   |   |
|   |   ---- raw
|   |        |
|   |        ----000.png
|   |        ----001.png
|   |        ----002.png
|   ----ch006
|   |   |
|   |   ---- raw
|   |        |
|   |        ----000.png
|   |        ----001.png
|   |        ----002.png
```

In our case we have the raw files in the .jpg format, and four digits per chapter number, so after made the following changes

![project-window-after-fixing](https://github.com/ChiriVulpes/MagicTranslator/assets/3199994/245dc7e6-af29-480b-ab05-f0cd0faa4a2c)

And lo and behold: our project shows up properly.

![main-menu-after-fixing-project](https://github.com/ChiriVulpes/MagicTranslator/assets/3199994/b14faac7-ec28-43e8-933a-1c858da3fa0d)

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