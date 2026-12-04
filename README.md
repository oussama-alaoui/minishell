# minishell — a small UNIX shell in C

A from-scratch implementation of a small shell in C, built as a team project at 1337. The code is organised into `parsing/`, `builtins/` and `exection/` (execution) modules around the `minishell.c` entry point.

## What I learned

- Lexing/parsing a command line (quotes, expansions, pipes, redirections)
- Process creation and execution (`fork`, `execve`, pipes, file descriptors)
- Implementing shell builtins in C
- Signal handling and environment variables

## Build & run

```bash
make
./minishell
```


## About

A [1337 Coding School](https://1337.ma) (42 Network) project by Oussama Alaoui Chrifi.

## License

MIT — see [LICENSE](LICENSE).
