# `client/src/app/hooks.ts`: typed Redux hooks

`useDispatch.withTypes<AppDispatch>()` and `useSelector.withTypes<RootState>()` create versions of
the react-redux hooks that already know the store's types. So
`useAppSelector((s) => s.auth.user)` is fully typed without writing `(s: RootState)` every time, and
dispatching a thunk is type-checked.

*Remove it and:* every component repeats the type annotations, or uses untyped hooks and loses
autocomplete and error checking.
