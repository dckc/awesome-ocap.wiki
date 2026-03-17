The python language doesn't enforce encapsulation. Moreover, the [We are all consenting adults](https://python-guide-chinese.readthedocs.io/zh_CN/latest/writing/style.html#we-are-all-consenting-adults) norm means that [[OCap Discipline]] is not likely to become widely adopted. But  OCap Discipline in python brings the same auditability and testability benefits that it does in other contexts.

  - **Memory safety and encapsulation**
      - Python is memory-safe.
      - Python doesn't enforce encapsulation; it's a coding convention.
        - vs. python community norm: "we're all adults here"
  - **Primitive effects only via references**  
    _aka no [ambient authority](https://en.wikipedia.org/wiki/Ambient_authority)_
      - Python doesn't enforce this; it's a coding convention
      - Only import powerful functions inside a scope set off by `if __name__ == '__main__':`
         - I/O:
           - pass around `pathlib.Path` objects instead of using `open(str)`,
             which is like casting an int to a pointer
           - pass around `urllib.urlopener` objects instead of using `urlopen(str)`
             - bonus: wrap urllib objects in pathlib API
        - other sources of non-determinism: random numbers, global mutable state

for example: [Practical production python scripts](https://www.madmode.com/2019/python-eng.html)

```python
def main(argv, stdout):
    ...

...

if __name__ == '__main__':
    def _script_io():
        from sys import argv, stdout

        main(argv, stdout)

    _script_io()
```

## Style Guide, Tooling (WIP)

 - [OCap style guide, lint tools for .py #69](https://github.com/dckc/awesome-ocap/pull/69)

## References
  - 2019-07-22 [Practical production python scripts](https://www.madmode.com/2019/python-eng.html) in MadMode by dckc
  - 2020-03-11: [kumc-bmi/naaccr-tumor-data](https://github.com/kumc-bmi/naaccr-tumor-data/blob/master/CONTRIBUTING.md#ocap-discipline-in-python)
  - 2009-03-06: [Neopythonic: Capabilities for Python?](https://neopythonic.blogspot.com/2009/03/capabilities-for-python.html) by Guido van Rossum
    - in response to [Tav's Blog » A Challenge To Break Python Security](http://tav.espians.com/a-challenge-to-break-python-security.html)
  - 2008-09-18 [CapPython, an object\-capability subset of Python \[LWN\.net\]](https://lwn.net/Articles/299692/)


