# Spying

### Prefer the built-in `expect` functions for verifying calls

The built-in functions are more readable than checking the internal fields of the `Spy` object directly.

```TypeScript
// src/app/profile/profile.component.spec.ts
const usersServiceGetUserSpy: jasmine.Spy = spyOn(TestBed.get(UsersService), 'getUser')
  .and.returnValue(of(userMock));

// Prefer this:
expect(TestBed.get(UsersService).getUser).toHaveBeenCalledTimes(1)
expect(TestBed.get(UsersService).getUser).toHaveBeenCalledWith('bob');

// Over this:
expect(usersServiceGetUserSpy.calls.count()).toEqual(1);
expect(usersServiceGetUserSpy.calls.argsFor(0)).toEqual(['bob']);
```

### Use `callFake()` if the internal logic doesn't matter to the test

Sometimes, the internals of a function don't matter to a specific test case and thus can be ommited using `callFake()`. When the logic of such path has already been tested by another test and the current context only needs a certain piece of information, the fake call will provide it without having to go through that path.

```TypeScript
// src/app/profile/profile.component.spec.ts
const usersServiceGetUserSpy: jasmine.Spy = spyOn(TestBed.get(UsersService), 'getUser')
  .and.returnValue(of(userMock));

// Prefer this:
usersServiceGetUserSpy.and.callFake((userId) => {
  return of(userMock);
});

// Over this:
usersServiceGetUserSpy.and.returnValue(of(userMock));
```