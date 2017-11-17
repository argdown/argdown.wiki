## What is the difference in Argdown between `-` and `><`?

Example:

```html
[Vegetarianism]
  - [Omnivorism]

[Omnivorism]
  - [Vegetarianism]
```

is the same as?

```html
[Vegetarianism]
  >< [Omnivorism]
```
### The short answer

The short answer is: `-` is used for defining a contrary statement relation, `><` is used for defining a contradictory statement relation.

If we look closer, the answer is a little bit more complicated.

### Using `-`

`-` can be used between (I am leaving out the line break and indentation for simplicity's sake):

1. two statements `[A] - [B]`
2. two arguments (with or without reconstruction) `<A> - <B>`
3. an argument and a statement (with or without reconstruction) `[B] - <A>`

ad 1.) In the first case `[A] - [B]` is interpreted as defining a contrary relation between two statements A and B which means: If [B] is true, then [A] is false. Those schooled in logic will know that this does not also mean that if [B] is false, [A] will be true. The difference between a contrary and contradictory relation is precisely that this second relation is only implied by the latter, not the former.

From the logical relation between sentences expressed in `[A] - [B]`, dialectical attack relations are derived, if B is a conclusion of an argument.

ad 2.) In case 2.`\<A\> - \<B\>` will simply be interpreted as an "informal" attack relations that has not been logically reconstructed yet. We can not say which premise in \<A\> is attacked by \<B\>, we simply state, that some premise is.

ad 3.) In case 3. how '[A] - \<B\>' will be interpreted depends on the state of \<B\>. If it is not reconstructed, it will once again be simply interpreted as an informal dialectical attack relation. If \<B\> has been reconstructed, '[A] - \<B\>' is interpreted as expressing a contrary relation between \<B\>'s conclusion and [A] and thus also as a logically reconstructed dialectical attack relation of \<B\>.

### Using `><`

`><` can only be used between two statements or a reconstructed argument and a statement. In both cases a contradictory relation between two statements is expressed. Depending on if one of those statements is used as a conclusion in an argument, logically reconstructed attack relations may be inferred from this logical relations.

- `[A] >< [B]` means: If [A] is true, [B] is false. And if [A] is false, [B] is true.

- `<A> >< [B]` or `[B] >< <A>` means: If \<A\>'s conclusion is true, [B] is false. And if \<A\>'s conclusion is false, [B] is true. Because one of the statements is used as a conclusion in the argument \<A\>, this defines also a logically reconstructed attack relation of <A>.

## What is the default direction of `-` and `+`?

'-' is only a short form of '<-`
'+' is only a short form of '<+'

In all these cases the statement or argument of the current line is the source of the relation, while the parent statement or argument is the target. Thus, these relations define 'outgoing' relations for the element in the current line, while '->' and '+>' define 'incoming' relations of the element in the current line.

