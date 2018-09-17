## GitHub basic rules
### Branches naming ###
Do not push directly to master or release branches. Push to your own, task's related branch, when finish works on the task, create pull request with review request (as a base for pull request set current release branch).
List of branches:
* `protected-POC` - Proof of Concept branch - we merge SprintXX branches into this one
* `protected-SprintXX` - i.e. Sprint01 etc. - branches for current sprint, dev branches are merged into those
* `dev-*` - development branches used for current works

Development branches naming: `dev-<gitgub_user_name>-<github_task_number>`

(GitHub taks ID format is: `#<number>`)

### Commit messages ###
Commit message shall contains:

1st line: `[<github-task-id>] <clickup-task-title>`

next lines: Your description of works done

Pull Request Commit Message:

`<Commit message from merging branch> resolves <github-task-id>`

### Example ###
Branch:

    dev-jacek-bulatek-#2

Commit message:

    [#2] Test issue reference in commit message

Pull Request Commit Message:

    [#2] Test issue reference in commit message resolves #2

Remember!!! After reviewing and merging pull request move task in Projects tab from 'Under Review' to 'Done'.

## GitHub workflow for issues excluding bugs

![GitHub workflow](https://lh3.googleusercontent.com/no7Ae9SntaVW3YNBu3PEgPy-0YVvdrjnd5vut_unZLMunl2SnuP3XY9VdIcRt6rXDVKtB9x1WYpMCFNFo1u-XTYVIAr907mD4DNubw6_HaqD2jEQ27mV0c-tBNF1E17bT26e7_3HgBlm7-rEN8ZBrOEdp01T2dx9LY67sYWBt-1nVqV5b1dZqPcxAVdDn5OAA1hazkO__uzUc8WPABE1dpzvdGa1XixKRdcnlmJ_M5Pyb-XPrK8yiuyj9mhXGCjlDuDYs9PqqKJIQC2SuzBZXww9laB2lTlXvlG1_e5iwg2PlJVgsjq48iC_mo5BgY3vDEUBsytjbV9fFqYOZuWEBbLxE23JNj6Ub10p5WT4TvkW3sA22kDk6p4cSpGLp0y7nyMP-vgofdpog6WDPKT0i66fLLrtLPdoXATKUM9aJ7IGRMkWzvUrRU52uOaKeDk9t5YFN2b-R8gE2JUhzqHU06wZs4tdEsTlcKr0PDV-3xie3vB7BP-s04Y2UHqZGoZL4_Vk455RmdMJIKvTspkQr7egYQ-wWaCp5EPcR3JMztQ-FsNJhYncmx_zS-UUhVtTEOoupDQleWHBlgNKVDd66MUtSsnroy45R_SPZLycyno5IovHfFwgyE1osEOdLJeEYJeQNT6BtYO4KcnSIUjDaVw8oKxkHZCFIzQ=w494-h778-no)


## GitHub workflow for bugs

![GitHub workflow for bugs](https://lh3.googleusercontent.com/bgMHpc3PJA55nsoqhMOrTqb6JYw6AfMREARrcmLr0jSSO62hzHQY9EJ37OLQ5BThivdaD6agCG98ofDTFFtV0bKLE1dxhDkSEIluRmlu8H-921Cy5ABDdgy8--Uhu4hcFTy5TNYKe1aCjCNtiM9A9AGeOYkVCzp-TN5VGziWfeUqTCsba5EdLLIHQXB0pHDgt-uySs-G9S7cdTt_BP2t8Dm5un_zpPDrJ3vPEjvrdyfHpRCWxkt0wrvH98hxTzaZOipxSTKcYjT07QeMXscHOYbzFhiruYVRP_On4UPK-twDdJ0cOUX-RET18nHra85OEv4cJ4ANJc93OUDRGHtJyfmAg6sMvazUyzCDip6FOzC0WnpHajMGBcc7fQlBKd1GnaH0X6-AqfOqUFKGsS3hy6V98B0hAvt3bEmsJ_HPD90Ky06kKL22LCUTnXcpVij8uOJuSfvP0Pl9GgHcfotwt5iNDODr4QXuMht_3bpqFSlHmCSK53BPWBrMZx6d9Y1HgBHUUphvK3aRz9Y_pX-mAatp9k3dbGHbUFWk5uQe-Wm622RD5D6mO8KGcna5Zpud49eT9EHLuxHph3EL3vUQ06cPXpBHpM-PxZwewx9YZ_1LuWIEdjSt85bLT63ECqOuQcXz0fyzvVpxYkA7HwI7nqO6XrqegNsqcK0=w485-h892-no)