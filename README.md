# Hi, I’m hsiaosiyuan0.

I wrote a JavaScript engine in Rust to learn what happens after you hit Run. Later I gave QuickJS a debugger so I could stop halfway through an expression. Here’s how my QuickJS fork executes `return a + b`.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="./assets/slowjs-trace-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/slowjs-trace.png">
  <source media="(max-width: 640px)" srcset="./assets/slowjs-trace-mobile.gif">
  <img src="./assets/slowjs-trace.gif" width="884" alt="SlowJS runs add(19, 23). The instructions get_arg0 and get_arg1 push both arguments, add leaves 42 on the stack, and return hands it to the caller.">
</picture>

[Follow the `+` into the VM →](https://github.com/hsiaosiyuan0/slowjs/blob/ea09d498df8df07af4e66dd9b21e94e8c6095f9c/src/vm/exec.c#L1733-L1745) · [Open the SlowJS debugger](https://github.com/hsiaosiyuan0/slowjs#debugger)

### Pick a rabbit hole

- **Give Woody a new command.** My macOS editor lets me turn a repeated edit into a QuickJS or Go plugin and call it with ⌘⇧P. [Write a Woody plugin →](https://github.com/hsiaosiyuan0/woody#add-a-command-of-your-own)
- **Follow a closure into the VM.** In naive, the `CLOSURE` instruction connects a new JavaScript function to the variables it captures. [Read the Rust implementation →](https://github.com/hsiaosiyuan0/naive/blob/a3826729df484cf17e5732745b6e04e19f1fc784/src/lib/vm/exec.rs#L386-L405)
- **Put Lua in a Vue component.** My Lua compiler can turn a `<script lang="lua">` block into JavaScript. [See the jlua example →](https://github.com/hsiaosiyuan0/jlua#jlua)
- **Build a language called `hi`.** I wrote a Chinese tutorial that walks through building its interpreter in JavaScript. [Read icj · 中文 →](https://github.com/hsiaosiyuan0/icj#readme)

Away from the VM, I’ve been tracing the poet Su Shi’s travels on a map. [Explore 山河 · Shanhe →](https://github.com/hsiaosiyuan0/shanhe#readme)
