# Table of Contents

- [Spy](#spy)
  - [Prefer verbose `expect` functions](#prefer-verbose-expect-functions)
  - [Prefer `callFake()`](#prefer-callfake)
  - [Spying on `@ViewChild`](#spying-on-viewchild)
- [Route Parameters – `ActivatedRoute`](#route-parameters--activatedroute)

# Spy

### Prefer verbose `expect` functions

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

### Prefer `callFake()`

Sometimes, the internals of a function don't matter to a specific test case and thus can be ommited using `callFake()`. When the logic of such path has already been tested by another test and the current context only needs a certain piece of information, the fake call will provide it without having to go through that path.

```TypeScript
// src/app/profile/profile.component.spec.ts
const usersServiceGetUserSpy: jasmine.Spy = spyOn(TestBed.get(UsersService), 'getUser')
  .and.returnValue(of(userMock));

// Prefer this:
usersServiceGetUserSpy.and.callFake(() => of(userMock));

// Over this:
usersServiceGetUserSpy.and.returnValue(of(userMock));

// Either way, check the arguments:
expect(TestBed.get(UsersService).getUser).toHaveBeenCalledWith('bob');
```

### Spying on `@ViewChild`

`@ViewChild` spying can be achieved by supplying the field's value manually, like in the following:

```TypeScript
// src/app/profile/profile.component.ts
@ViewChild(FeedComponent) feedComponent: FeedComponent;
public updatePosts(): void {
  this.feedComponent.getPosts();
}

// src/app/profile/profile.component.spec.ts
component.feedComponent = new FeedComponent(TestBed.get(PostsService));
spyOn(component.feedComponent, 'getPosts');
component.updatePosts();
expect(component.feedComponent.getPosts).toHaveBeenCalledTimes(1);
```

# Route Parameters – `ActivatedRoute`

In some components, some details are retrieved using `ActivatedRoute`:

```TypeScript
constructor(private route: ActivatedRoute) {
}

this.route.snapshot.paramMap.get('id')
```

To mock this action in the unit tests, the `TestBed` configuration should have a the `ActivatedRoute` provided, similarly to the following:

```TypeScript
import { ActivatedRoute } from '@angular/router';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { RouterTestingModule } from '@angular/router/testing';

let component: /* component class */;
let fixture: ComponentFixture</* component class */>;

beforeEach(() => {
  TestBed.configureTestingModule({
    imports: [RouterTestingModule, /* other imports */],
    providers: [
      {
        provide: ActivatedRoute,
        useValue: {
          snapshot: {
            paramMap: {
              get: anyArg => 'bob',
            },
          },
        },
      },
    ],
  }).compileComponents();
  fixture = TestBed.createComponent(ProfileComponent);
  component = fixture.componentInstance;
  fixture.detectChanges();
});
```