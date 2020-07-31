This section is based on the a draft of a book: https://www.cs.utexas.edu/users/vl/teaching/378/ASP.pdf and for more information you can go to the link provided.

## Basics
ASP stands for answer set programming and it is a form of logic programming. Every line in an asp file is called a rule and it has both a head and a body with the syntax:

head :- body.

The colon dash is supposed to represent an arrow and is to interpreted as “if” and a period is to indicate the end of a rule. So the rule reads that if the body is True then the head is True. An example is:

`bird(X) :- penguin(X).`

This means that if X is a penguin then X is a bird. As you may have noticed capitalized identifiers are used as variables but if the name is of a specific object then it is not capitalized. Some special cases of rules are if the rule has a head and no body or vice versa. If the rule has no body that means that the rule is a fact that is always true. An example of this is:

`penguin(t)`

This means that t is a penguin and this is a fact that is always True. The other case is if the rule has a body and no head. This is called a constraint and its used to eliminate some possible answer sets. A constraint specifies what is invalid and says that if the solution has this rule, then it is not a solution. For example, lets say we have two variables 1 and 2 then the solution set can be {Ø}, {bird(1), bird(2)}, {bird(1)}, and {bird(2)}; however if we add the constraint:

`:-  bird(1), not bird(2).`

Then that the answer set changes to {Ø}, {bird(1), bird(2)}, and {bird(2)}. The answer set {bird(1)} does not work anymore because it violates the constraint since it includes bird(1) and does not include bird(2). An important thing to note is the negation in the rule since there are two kinds of negation. The first negation is – which is known as strong negation and it means that it will be the opposite of the outcome. For example if bird(X) is False then -bird(X) is True. The second negation is “not” and it is known as “negation a failure”. This negation can be understood as there is no evidence. Additionally, commas are similar to “and” in logical expressions.

Now with all information lets give another example. Say we are given this information about the zoo:

| animal   | number of each animal |  
|----------|-----------------------|
| tiger    | 2                     |
| monkey   | 13                    |
| elephant | 3                     |
| giraffe  | 5                     |

We can then represent the information like:

`num(tiger, 2) num(monkey, 13) num(elephant, 3) num(giraffe, 5)`

Now if we want to create a list of animals that have a larger count then the elephants we can write the rule:

`high(A) :- num(A,S1), num(elephant,S2), S1 > S2.`

Here we have A, S1, and S2 as the variables and elephant is a symbol. The symbol num is used to get the amount of that animal in the zoo. Submitting a query high(A) would give us A = monkey and if done again will give us A = giraffe. Another request will output no since there are no more animals that have a count higher than the elephants.

## Directives
Directives are used to tell Clingo how to process the rules and begin with a “#”.

The #show directive tells Clingo to show some parts of the stable model and hide all others. For example if we have a program:

`p. p(a). p(a,b).`

Then the stable model would be all of them since they are all facts. However, if we add:

<pre><code>p. p(a). p(a,b).  
#show p/0. #show p/2.</code></pre>

Then the stable model becomes:

`p. p(a,b).`

As you can see the number after the slash is the argument for the directive so only the indexes 0 and 2 are shown and 1 is left out of the stable model.

Another directive is #const and it is used to create a symbolic constant. If we use the previous example with the animals in the zoo we could write:

`#const m0=monkey.`

This would substitute monkey with m0 for the rest of the file. This directive is not necessary if you add the following to the command line:

`-c m0=monkey`

The directive #include is another directive that is used to add files that relate to the file you are editing. This is helpful if a program needs another file but in the command line you do not want to specify the file. For example if file X.lp needs file Y.lp to run then you can add the following line anywhere to X.lp:

`#include “Y.lp”.`

This will allow you to just run:

`clingo X.lp`

instead of:

`clingo X.lp Y.lp`

However you can also just use the *.lp to include all .lp files.

## Aggregate
Like the directives, aggregates also use the pound sign to signal that it is an aggregate and are used as functions for sets.

#count calculates the number of elements of the set.  
#sum calculates the sum of a set of integers.  
#max calculates the max element of the set.  
#min calculates the min element of the set.  
#inf the minimal element (infimum).  
#sup the maximal element (supremum).  

To optimize the stable model, you can use the directives #maximize and #minimize which are used to improve the stable model after an aggregate is used. Additionally when these directives are used an optimization number will appear in each solution which will tell the total weight of the item used to measure the quality.
 
## Comments
If you want to add comments to explain different parts of the code then you can use the “%” and that line would be disregarded by Clingo.

## Arithmetic
There are various symbols used to do arithmetic.

\+ addition  
\* multiplication  
** exponentiation  
/ integer division  
\ remainder  
|| absolute value  
.. intervals

For the intervals, if you have the expression 0..3 then that is the set {0, 1, 2, 3}. In addition to intervals there is also pooling. To explain pooling lets say we have 4 facts:

`p(0). p(1). p(2). p(3).`

With pooling we can group these facts to abbreviate it to:

`p(0; 1; 2; 3).`

## Choice rules
A choice rule is a rule that can create multiple stable models and will leave it to Clingo to choose one that works. Choice rules are represented with curly braces, for example:

`{p(a), q(b)}.`

This rule creates four stable models {, p(a), q(b), p(a) q(b)} and the amount of stable models that are shown can be specified on the command line. The default is 1 but 0 is used to find all of the stable models.

`$ clingo test.lp 0`

This line would give

<pre><code>Answer: 1  
  
Answer: 2  
q(b)  
Answer: 3  
p(a)  
Answer: 4  
p(a) q(b)  
SATISFIABLE</code></pre>

Additionally you can add bounds to the braces to limit the elements of the stable model. For example, if we take our previous example and add:

`1 {p(a), q(b)} 2.`

This would limit the stable models to ones with 1 or 2 elements so the first solution is not valid since it has 0 elements. As such we get the following solutions:

<pre><code>Answer: 1  
q(b)  
Answer: 2  
p(a)  
Answer: 3  
p(a) q(b)  
SATISFIABLE</code></pre>  

If the two number are the same then it can also be written as:

`{p(a), q(b)} = 1.`

## Anonymous variables
An anonymous variable is a variable that is used when the choice of the variable is irrelevant and it is represented by an underscore. For example if you have the program:

<pre><code>{p(1..2)}.  
:- not p(_).</code></pre>

This would create three stable models:

<pre><code>Answer: 1  
p(2)  
Answer: 2  
p(1)  
Answer: 3  
p(1) p(2)  
SATISFIABLE</code></pre>  

To explain this, we have to understand that Clingo “projects out” the anonymous variables using auxiliary predicates. For example with the previous program it would be projected out as:

<pre><code>{p(1..2)}.  
aux :- p(Var).  
:- not aux.</code></pre>  

So with this it would eliminate the solution that is empty. Additionally if the underscore is replaced with Var then the program would be unsafe. An unsafe program is one that contains a stable model that is possibly infinite.