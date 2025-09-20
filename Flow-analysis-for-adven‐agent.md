## ``__main__``
Top level code environment
- runs ``main()`` with asyncio
- I think that allows for network and subprocess concurrency
> Oddly it has a try/finally, maybe that should be in ``main()``

## ``main()``
- starts the session
- builds the agent, simply creates a new Agent object with configuration
- runs the REPL loop via ``run_demo_loop``
> The session is created in the top level as a singleton

## ``build_agent``
Simply creates an ``Agent`` object with:
- name
- model
- instructions
- tools
> There are only two tools: ``game_eval``, ``game_reset``

## class ``AdventSession``
Provides an interface to the REPL via ``expect``. It has four methods:
- start
- stop
- ensure_running
- eval
It also declares the following with typing.Optional for type coherence:
- repl: used to send a command the the game
- proc: used to access the game subprocess

### method ``start``
- initializes proc with a ``pexpect.spawn`` of the adventure executable
- initializes repl wrapper to sent/receive data to the game

## ``run_demoloop``
- parameter is agent
- which exposes methods in AgentSession
- uses``input_items: list[TResponseInputItem] = []``
- gets user input with hard-wired ``input("<prompt>")``
- sends result to ``Runner.run_streamed``
- result events are only printed

> Need to change input prompt in ``agents/repl.py``. Need to figure out wher the real on is. 
> The demo code is just supposed to print the output.




