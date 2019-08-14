## WHY

So if you are on a software development or testing team, do you ever find yourself asking: What build files need to be updated? What features are ready for testing? Is this a known issue? Or do you keep hearing, “That’s a known issue; we don’t test that feature.” If your answer is yes, then you will appreciate the value of release notes.

Especially in Agile team, which means faster and more frequent releases, with more features being released, more bugs/improvements/ changes in general happening. You need to keep yourself in the loop with release notes.


## HOW

There are some tipes for writing release notes:

#### 1.Provide Detail

“Bug fixes and improvements” — this isn’t helpful. What was fixed? What was improved? Provide those details; your users want to know.

#### 2.Keep Them Organized

In any given release, you could have bug fixes, new features, improvements, and maybe even deprecated features. Therefore, organizing your release notes in a way that is easy to read allows your users to quickly scan your notes for what they’re looking for. Use headers, bullet points, and break things out into different sections.

## TEMPLATE

A good release notes should include the following information:

**1. A Build Identifier:** 
```
A build identifier helps a person keep track of what changes occurred in which release of the product.
```

**2. New Functionality:**
```
Include information on new features or functionality that you’ve added in this release.
```

**3. Removed Functionality:**
```
Detail the features or functionality that you’ve taken out in this release.
```

**4. Fixes:**
```
Discuss any errors or bugs that have been fixed in this release and their ticket number.
```

**5. Advice for Testers:**

> if it is a external release notes, should remove this part. (External for the Client and End Users)

```
For example, let your testers know that a change was made to feature ‘A’ and this may have a ripple effect through other features. This allows your testers to improve their testing efforts.
```

**6. Outstanding Issues:**
```
Include features that are not fully implemented or that are released with known errors. When applicable, let your tester know the workarounds for these issues.
```
<br/>

This is an Release Note created on Github:
![](https://github.com/breathfisheva/images-library/blob/master/Screenshot%202019-08-14%2011.29.15.png?raw=true)


> About how to create release notes on Github, you can refer to https://help.github.com/en/articles/creating-releases