<h2><a href="https://www.codechef.com/learn/course/time-complexity/COMPLEXITY01/problems/TIME02" target="_blank" rel="noopener noreferrer">TIME02 — What will be the time complexity of the given algorithm?</a></h2>

| | |
|---|---|
| **Difficulty** | Difficulty: 450 |
| **Language** | a = 1 b = 2 print(a + b) |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [CodeChef TIME02](https://www.codechef.com/learn/course/time-complexity/COMPLEXITY01/problems/TIME02) |

## Topics
_No tags available_

---

## Problem Statement

<div class="_problemStatementWrapper_bh3c4_33"><div class="_problemBodyContent_bh3c4_71"><h3 class="notranslate">Finding time complexity - Rule 1</h3><p>To find out time complexity of an algorithm, we look at the number of operations performed based on the input size.</p>
<p>Let's take a look at the below code:</p>
<pre><code class="language-python">a = 1
b = 2
print(a + b)
</code></pre>
<p>In the above algorithm, there is no input. In total three operations are being performed in three lines. Every single operation is denoted as O(1) (pronounced as Big O of 1).</p>
<p>Thus, for the above example, we have time complexity as <code>O(1) + O(1) + O(1) = 3 * O(1)</code></p>
<p>But we denote the time complexity of the above algorithm as O(1), ignoring the constant 3.</p>
<h4>Rule 1 - Ignore the constants</h4>
<p>When calculating time complexity, we ignore the constant values because they don’t matter when the input size becomes large.</p>
<p>Thus O(1), 5 * O(1), 8 * O(1) are all O(1)</p>
<h3>Task</h3>
<p>What will be the time complexity of this algorithm?</p>
<pre><code class="language-python">a = 4
print(a)
</code></pre><div></div></div></div>