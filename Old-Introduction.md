> [!NOTE]
> Some gifs or info may be outdated. The project is in constant motion, exploring in all directions.
> Not all directions suggested here will be followed.

Imagine roads driving cars. Imagine a sculpture deliberately shaping the way the wind flows around it.

Imagine, now, a programming environment that *runs around* passive programs, instead of active programs *running in it*.

An environment that flows and adapts itself based on its population of programs, each one static -- a pile of symbols, that's it. Think HTML, but an actual general-purpose programming language. No `for`s, no `while`s, no `if`s.

Remember the sculpture? Not only the sculptor crafts it, but also the wind -- the environment. The sculptor can be very smart and design their sculpture with that in mind.

Sure.

But how do you do anything practical with such an arrangement? Enter *symbolic physics*, *pattern matching*, and *feedback*, among many other peculiar techniques!

With symbolic physics, your program will likely look like a carefully engineered structure of symbolic "ramps", connected by "wires", containing "observers", with relations set up between different spots of the entire concoction -- *the document*.

You may want to set up some "node factories", too. A document consists of *nodes*, and you can make nodes that make other nodes on demand. They will look around using *pattern matching* and make whatever is necessary.

You'd then seed everything with some values -- and observe how they literally "roll down" the ramps, flow through wires, are observed, and nodes are synthesized based on them.

Chain reactions, *feedback loops* (see the word loops here?), and user interaction may alter the flow of data. They open one pathway and close another, leading observers to trigger further effects. No `while`s, no `if`s, and yet it loops and decides.

![d7-ramps](https://github.com/user-attachments/assets/c90cb30e-df82-4222-9b4e-d5bda6219d47)

Instead of having a program in the usual sense, one that perhaps evaluates to `42` -- in other words, one that *decays* or *destroys* itself with computation, -- with Wirewright, you'd have a program that *heals* itself.

So you set up a world and that world has a custom kind of physics running in it, *symbolic physics*. It detects "gaps" and fills them as necessary, but at no point would the world pop out of existence with the answer `42`. At most, you'd have a slot of some kind right there in the program show `42`, and if you change the inputs, you'd see a different number in that same slot.

![d7-feedback](https://github.com/user-attachments/assets/60367d15-b835-4d4e-b0bf-3bb04bac4b57)

So that's roughly what I'm trying to implement here with Wirewright. An environment that adapts to programs, for programs that adapt to environments. No more clockwork!

![d7-circuit](https://github.com/user-attachments/assets/44c03f10-d65d-44c8-b15c-52327862dd65)

I'm working really hard on Wirewright, because I think this idea deserves to exist. It definitely has cons just as it has pros, of course. But before detailing them, it'd be nice for the thing to exist first.

Documentation is scarce and the code is in flux. There are no version numbers yet. Everything is a prototype. Large parts of the project are being written and rewritten at the moment. I believe that if this thing is going to work, then its scope would be similar to web browsers (quite unfortunately for me!) And that's no easy task. The project is quite small at the moment (~40kloc-ish, depends on how you count) -- given the scope, that is. My expectation is that it will grow very much, because foundational things like terms are currently implemented in a very naive way, making the whole thing rather slow. They'd require data structures that are vastly smarter and more complex. Think of it this way: right now I have slow, stupid general paths for everything. In the future I'd like to have lots and lots of fast paths, and a smart general path. This is expected to grow out of control, unfortunately. But that's how things stand, don't they?

On documentation, I'm part lying here. There's lots of docs, you just have to look for them. The levels of boredom I experienced while writing them you can't even imagine! User docs can be found by searching for `# |@ ` in the code; do a grep or something. I just don't have the time to write a front-end that would scrape and show them. Code docs (Crystal) are OK although I don't expect anyone other than myself to read and understand them.