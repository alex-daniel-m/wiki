# Wiki

## Build

```
pandoc document.md --pdf-engine=xelatex -o document.pdf
pandoc document.md --pdf-engine=xelatex -H header.tex -o document.pdf

pandoc 2_types.md --pdf-engine=xelatex -H header.tex -o 2_types.pdf
pandoc 6_frontend.md --pdf-engine=xelatex -H header.tex -o 6_frontend.pdf

pandoc 2_types.md --pdf-engine=xelatex --highlight-style=pygments -H header.tex -o 2_types.pdf
pandoc 6_frontend.md --pdf-engine=xelatex --highlight-style=pygments -H header.tex -o 6_frontend.pdf
pandoc 1_general.md --pdf-engine=xelatex --highlight-style=pygments -H header.tex -o 1_general.pdf
```

Styes for highligh syntax:

```
pygments
kate
monochrome
espresso
zenburn
haddock
tango
breezedark
```

###

`Me:`

Voy a escribir esto en español, pero quiero que siempre sean las respuestas y explicaciones en Ingles. Yo voy a hacer preguntas en ingles (porque estoy estudiando ingles), quiero que me corrijas la gramatica y la explicación de la corrección en ingles.

Y la respuesta como tal a la pregunta de conocimiento que estoy haciendo, tambien en Ingles. Estamos de acuerdo?

`LLM:`

Yes, we are completely on the same page! I will always respond and explain things to you in English, even if you write to me in Spanish. Moving forward, whenever you ask a question in English, our workflow will look like this:

- Grammar Check: I will review your English text, gently correct any mistakes, and explain why the change was made so you can learn the rule behind it.

- The Knowledge Answer: I will provide the actual answer to your technical or business question right after the grammar check.

Whenever you are ready, fire away with your next English question! I'm excited to help you both with your English fluency and your architectural/business ventures.