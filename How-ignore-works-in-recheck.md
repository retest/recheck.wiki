# How ignore works in recheck

## Ignore during diffing

In principal, we create a diff for everything that differs and put that into the result file. Then it is up to the UI (GUI or CLI) to hide ignored differences. This is pretty much inline with how Git works – the diff is there, it just doesn't show up when ignored.

The advantages of this approach are as follows:

- You can change the rules of what to ignore and instantly see the impact.
- It is inspection / revision save – every change is documented. This is a concern for a small amount of customers / users.
- "Hidden" changes (technical changes that are usually invisible to the user) are treated as any other change and are presented as such. This allows to use such technical differences also in the matching algorithm.
- It makes the diffing algorithm easier to implement.

## Ignore during matching

When creating a diff, recheck first matches every element of the Golden Master (expected) to every element of the current state (actual). Then the diff is created for those "matched" elements. This way, it doesn't matter if the order or placement changes.

But if there are irrelevant attributes that differ, they can confuse the matching algorithm. E.g. for many web pages, the ID attribute is a great identifier. But with some frameworks, the ID attribute is generated randomly.  When additional, "real" changes come on top, this can sometimes confuse the matching algorithm. So in those cases, you want to ignore the ID attribute during matching. However, these attributes are usually ignored globally. So for those cases, we have a simple [system property](https://docs.oracle.com/javase/tutorial/essential/environment/sysprop.html) that can be set: `de.retest.recheck.ignore.attributes` contains a list of _globally_ ignored attributes.