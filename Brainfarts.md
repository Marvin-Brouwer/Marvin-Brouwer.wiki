> [!Note]
> My section for ideas I'm probably never going to start (as opposed to my other ideas I'm probably never going to finish)

# Source Monitor

I really like the idea of https://github.com/ScottArbeit/Grace. However, I'm not sure if what we need is another CLI utility.

I'd like to have some source control that just watches... and that's it.

Features may include:
* Branches based on features by code, you work on a feature and you either switch or finish
* Like Grace, all your changes are tracked, however not sent to a server.
* When you switch a branch it switches EVERYTHING, using junctions/symlinks like pnpm.
  So no stashing
* Pr's are handled server-side, there is no client side merging.
* A pr is not a merge-request, it's finishing your feature and then the CI pipeline kicks in.
  Only when that's done, your feature is done.
* The repo file's names are superficial, meaning instead of a .git folder etc, you have a `.repo.yaml` and a `.repo/` folder for internal stuff
  Maybe a `.pipelines/` for automation, but I'm not sold on the name yet.
* When you don't have a server running in your folder all you see is the readonly default folder showing your main's `.repo.yaml`, `.repo/`, and whatever's necessary
  * Then when running `sm watch` it switches the junction to your last opened branch (or main).
* When running in server mode, you get a REPL with few commands, like: `report`, `restore`, simple verbs
  * You `report` changes by selecting them and writing a message, this gets pushed
  * Once you're done you run a command for starting a pr, I'm not yet clear on the name`
    Now all the reports get grouped into a PR, no need to write any description, that's in your reports.
* The `.ignore.yaml` file resets the scope of the folder it's placed in, and will have an include mechanism, meaning you can include the root `-/.ignore.yaml` or any ignore provided by an installed package if you'd like. 

## hooks

See: https://youtu.be/LL01pLjcR5s?si=mKdQF1mWJiRacFpQ
And: https://www.youtube.com/watch?v=RAelLqnnOp0

We still need to support this though.
For the hooks use TS in a `.hooks` folder _**in the repo**_, then use "use server" or "use client" to scope, if none, it runs both.

It should be configurable but not be disabelable(with the lack of a better word),  
but, the hooks should have a max runtime. By default:

* Pre-commit (or its equivalent): 50ms
* Pre-push (or its equivalent): 2s

If they take longer, you can't commit them, if they take longer after committing you get a warning and the result of the hook is ignored.

## Automation

One of my biggest pet-peeves is the inability to group and reference inside of githubs yaml files.
I'd like my pipelines to be a simple scriptable interface, like maybe a sandboxed `.js` sdk, where you can run if statements and have static variables if you'd like.
Perhaps a dsl like language is the best course of action here?

## UX

Instead of "native applications" like the inventor of Grace will be doing.
I'd rather just have comprehensive plugins for IDE's like vscode's git tools.

## See also:

- https://github.com/Mohamedjcali/aya?ref=dailydev