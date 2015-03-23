# Latex Tipps for Writing Academic Papers

- Always use a ~ between (section, figure, listing) and its \ref to prevent line breaks in between.
```latex
%before
In section \ref{seclabel}
%after
In section~\ref{seclabel}
%even better using cleveref
In \cref{seclabel}
```
- Always use the short notation for citing multiple papers.
```latex
%before
\cite{a}, \cite{b}, \cite{c}
%after
\cite{a,b,c}
```
- Write in present tense whenever possible when presenting the approach
```latex
%before
we evaluated
%after
we evaluate
```
- Always put links into footnotes, not into the literature.
```latex
%before
\cite{bibtexkey-for-link}
%after
\footnote{See for more information at \url{LINK}}
```
- Do not put brackets around citations
```latex
%before
bla bal (\cite{a}) blub bla
%after
bla bal \cite{a} blub bla
```
- Do not use abbreviations too much. Try to reduce the usage of abbreviations to increase readability. Try to leave them out if possible.
```latex
%before
BTAs instantiate BTs within a BC.
%after
Business transaction activities instantiate business transactions within a business collaboration.
```
- When citing directly or adapting an image, figure or listing, the page number has to be given!
```latex
%before
Bla bla bla, adapated from \cite{a}.
%after
Bla bla bla, adapated from \cite[p. 8]{a}.
```
- Paper structure at the end of the introduction should be very short and concise. Refer to related work without revealing details, describe the structure of the following chapters and how they relate, but not more. 
- Formulate Research Questions in the introduction as questions. If there are more than two, number them (RQ1, RQ2, …)
- Always use a comma before and and or in an enumeration.
```latex
%before
something, another thing and the last thing.
%after
something, another thing, and the last thing.
```
- Prefer \textbf{} with two line breaks over description listings to save space
```latex
%before
\begin{description} \item[A] \end{description}
%after
TWO LINE BREAKS \textbf{A:}
```
- Variable names look cooler in math mode than when printed using tex alone
```latex
%before
C1
%after
$C1$
```
- Beware of too many footnotes. This may break the reading flow. Either convert them into text or leave them out.
- For large tables, use \scriptsize which is still readable but does not use that much space.
- Write numbers up to twelve always in letters instead in numbers within the text.
- Answer Research Question in Main Contribution Section and mention this in the conclusion.
- The term open source is written in small letters!
- When citing within captions, use \protect{} around the citation. In addition, use page numbers when referencing figures or listings from other sources.
- Place tables between different paragraphs to ensure that they are not placed on a single page and steal space.
- Use \usepackage[nospace]{cite} instead of \usepackage{cite}
```latex
Before [1], [2], [3], [4]
%after
[1-4]
```
