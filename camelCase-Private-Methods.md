It’s useful to camelCase private methods to differentiate them from public methods.

**Why would you want to differentiate them?**  For the same reason you want to differentiate private fields from other things in your type.
The change is subtle but useful.  It’s a visual aid to the reader that the method is private.
Consider the following method: it calls three other methods:

`public void DoSomething()`
`{`
  `DoFoo();`
  `DoBar();`
  `DoBaz();`
`}`

Which method(s) out of DoFoo() DoBar() and DoBaz() are private?  Obviously, you can’t tell without going to (or peeking at) the definitions of each of those methods.
Why is it important to know, at a glance, the accessibility of a method?  When you ‘land’ in a new file, you’ve probably got there from looking at a chain of other methods, probably in other types.  If you land there form looking at a method in another type, chance are the method is a public method.  Ideally, this public method should be small.  Scanning the methods that it calls should give you a quick overview of what it’s doing (or the behaviour it exposes).  If you can see at a glance that it calls mostly private methods, then it gives you more reassurance of the cohesiveness and quality of that type.  If you can see that it calls other public methods, then you need to be aware of the larger exposed area of the type; maybe that type doesn’t conform to the Single Responsibility Principle (granted, it may be have multiple public methods that are overloads or named differently as they take different input but ultimately do the same thing).
Something I often do is to look at all the methods of a type.  I often do this to gauge the amount that’s exposed (the less, the better).  Here’s there difference between having the DoXxx methods public and private (by using Ctrl+F12 in ReSharper)
public:
 


private:
 
… but here’s the difference with different casing for private methods:
 
The differences are subtle, but useful.  ReSharper has padlocks to signify privates, but having different casing gives us another visual aid.
The visual aid that different casing gives us is more pronounced in situations where there are no icons or other hints on the code; such as in code reviews.  
Conclusion
Different casing gives us a small but useful visual aid to the accessibility of a method. Accessibility is as important as to what the actual method does.  We should use a convention to differentiate private methods just as we have a convention to differentiate private fields.
