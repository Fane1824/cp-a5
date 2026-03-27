# Earley Parser - CP Assignment 5

A probabilistic Earley parser that finds the highest-probability parse tree for sentences under a given PCFG.

## Usage

```bash
cd src

# Basic parsing (outputs: tree, tree-with-spans, weight)
python3 parse.py <grammar.gr> <sentences.sen>

# Examples
python3 parse.py timeflies.gr timeflies.sen
python3 parse.py soldier.gr soldier.sen
python3 parse.py papa.gr papa.sen
python3 parse.py arith.gr arith.sen

# Show all parses (not just the best)
python3 parse.py --all-parses timeflies.gr timeflies.sen

# Show Earley chart
python3 parse.py --chart timeflies.gr timeflies.sen

# Verbose / quiet mode
python3 parse.py -v papa.gr papa.sen
python3 parse.py -q papa.gr papa.sen
```

### Output Format

For each sentence, the parser prints 3 lines (or `NONE` if no parse exists):
1. Best parse tree in parenthesized notation
2. Same tree annotated with `[start,end]` spans
3. Weight ($-\log_2$ probability)

```
(ROOT (EXPR (TERM (FACTOR (Num 3)))))
(ROOT [0,1] (EXPR [0,1] (TERM [0,1] (FACTOR [0,1] (Num [0,1] 3)))))
8.455324334921691
```

With `--all-parses`, all valid parses are printed (sorted by weight, best first).

## Files

| File | Description |
|---|---|
| `src/parse.py` | Probabilistic Earley parser implementation |
| `src/test_parser.py` | Automated test suite (44 tests) |
| `src/timeflies.gr/sen` | Grammar & sentence for Q1/Q2 ("time flies like an arrow") |
| `src/soldier.gr/sen` | Grammar & sentence for Q3 ("the man shot the soldier with a gun") |
| `src/papa.gr/sen` | JHU standard test grammar |
| `src/arith.gr/sen` | JHU arithmetic grammar |
| `report.md` | Assignment report (Q1-Q4) |

## Grammar File Format

Tab-delimited, one rule per line: `<probability>\t<LHS>\t<RHS>`

```
1       ROOT    S
1.0     S       NP VP
0.35    NP      N
0.4     N       time
```

Probabilities for rules with the same LHS must sum to 1. Comments (`#`) and blank lines are ignored.

## Running Tests

```bash
cd src
python3 test_parser.py
```

Tests verify:
- **JHU reference output** - tree structures and weights match `arith.par` exactly
- **Spans** - `[start,end]` annotations present and correctly formatted
- **--all-parses** - timeflies (2 parses), soldier (2 parses)
- **Custom grammars** - timeflies, soldier, papa
- **Edge cases** - unknown words -> `NONE`, blank lines skipped, incomplete sentences

## Algorithm

The parser implements the **Earley algorithm** with **Viterbi** (best-parse) tracking:

1. **Predict** - expand nonterminals using grammar rules (weight = rule weight)
2. **Scan** - match terminals against input words (weight inherited)
3. **Attach** - combine completed constituents with waiting customers (weight = sum)

Duplicate items are detected in O(1) via hash-based lookup. When a better derivation is found for an existing item, its weight and backpointer are updated. All backpointers are stored for `--all-parses` enumeration. Parse trees are reconstructed by following backpointers from the best completed ROOT item.

**Complexity:** $O(n^2)$ space, $O(n^3)$ time for grammar-constant n.
