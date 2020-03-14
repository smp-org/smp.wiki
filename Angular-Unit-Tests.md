Prefer spying on a call, but prefer the built-in `expect` methods for verifying the calls.

```TypeScript
// Prefer this:
afterEach(() => {
  expect(TestBed.get(UsersService).getUser).toHaveBeenCalledTimes(1)
  expect(TestBed.get(UsersService).getUser).toHaveBeenCalledWith('bob');
});

// Over this:
afterEach(() => {
  expect(usersServiceGetUserSpy.calls.count()).toEqual(1);
  expect(usersServiceGetUserSpy.calls.argsFor(0)).toEqual(['bob']);
});
```