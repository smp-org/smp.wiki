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