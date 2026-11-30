\# Code review vs formal configuration audit



A code review is an informal peer check of one specific change while it is being developed; for example, in pull request #2 the template was checked against the acceptance criteria in issue #1, and the review comment led me to add a Date field before merging. A formal configuration audit is different because it is a planned, independent check of the whole product, usually done before a release or before setting a baseline, rather than a check of a single change. It has two parts: the Functional Configuration Audit (FCA) checks that the product does what its requirements specify, while the Physical Configuration Audit (PCA) checks that what was actually built matches its documentation.

