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
