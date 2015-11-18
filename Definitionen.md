# Reguläre Ausdrücke
Sei Σ ein Alphabet mit {(,),0/,∪,∗}∩Σ = 0/.
Ein regulärer Ausdruck über einem Alphabet Σ ist ein Wort über dem Alphabet Σ∪{(,),0/,∪,∗}, das wie folgt erzeugt werden kann:

1. Jedes Element von Σ ist ein regulärer Ausdruck.
2. 0/ ist ein regulärer Ausdruck.
3. Falls α und β reguläre Ausdrücke sind, dann ist (αβ) ein regulärer Ausdruck.
4. Falls α und β reguläre Ausdrücke sind, dann ist (α ∪ β ) ein regulärer Ausdruck.
5. Falls α ein regulärer Ausdruck ist, dann ist $α^*$ ein regulärer Ausdruck.

# Reguläre Sprachen

Eine Sprache ist regulär, wenn es ein endlichen Automaten der Sprache existiert.

### Satz
Die Klasse der durch reguläre Ausdrücke beschreibbaren Sprachen ist genau die Klasse der regulären Sprachen.

# Reguläre Grammatiken
## Definition
1. Eine Grammatik G = (V, Σ, R, S) heißt rechtslinear, falls alle Regeln in R von der Form A→σB oder A→ε sind mit A,B∈V und σ∈Σ.
2. Eine Grammatik G = (V, Σ, R, S) heißt linkslinear, falls alle Regeln in R von der Form A→Bσ oder A→ε sind mit A,B∈V und σ∈Σ.
3. Eine Grammatik heißt regulär, wenn sie rechtslinear oder linkslinear ist.

### Satz
Die von den regulären Grammatiken erzeugten Sprachen sind genau die regulären Sprachen.