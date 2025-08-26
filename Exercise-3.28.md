# Statement
(b) Let $G = (V, E)$ be a graph and $t \in \mathbb{P}$.
Call an acyclic orientation $O$ and a (not necessarily proper) coloring $c \colon V \to [t]$ compatible if,
for all arcs \overrightarrow{uv} of $O$, we have $c(u) \leq c(v)$.
Show that if $|𝑉| = 𝑛$, then $P(G; -t) = (-1)^n$(number of compatible pairs $(O, c)$ ) $=: (-1)^n \alpha(G)$.

# Solution
$|E|$ に関する帰納法． $|E| = 0$ のときは $P(G; -t) = (-t)^n = (-1)^n t^n$ でOK.
$|E| \geq 1$ として $e\in E$ を適当に固定．
帰納法の仮定より $P(G; -t) = P(G \setminus e ) - P(G / e)
= (-1)^n \alpha(G \setminus e) - (-1)^{n-1} \alpha(G / e)
= (-1)^n (\alpha(G \setminus e) + \alpha(G / e))$
なので $\alpha(G \setminus e) + \alpha(G / e) = \alpha(G)$ が言えれば良い．

