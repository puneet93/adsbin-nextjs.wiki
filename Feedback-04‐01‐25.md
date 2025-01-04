# Feedback Puneet

I would like the code to be up to NextJS best practices and currently there are still some issues which make the code harder to understand.

The issues are:

- NextJS React Components should export the function name and the file name should be the same as the function name. Example:

PS. All the example filenames and content are just examples and should not be taken seriously.

Example filename: `title.tsx`
```
export default function Title() {
  return <h1>Title</h1>
}
```
Incorrect:

Example filename: `title.tsx`
```
export default function PageTitle() {
  return <h1>Title</h1>
}
```
- All components casing should be consistent and should be in `PascalCase`. Example:

Incorrect:

```
src/
  components/
    title.tsx
    Button.tsx
    mediaList.tsx
```

Correct:

```
src/
  components/
    Title.tsx
    Button.tsx
    MediaList.tsx
```

- All components should export ony one function. If you need to export more than one function, you should create a new file for that function.
- The NextJS App router can have seperate `components` folders per route. Example:

```bash
app/
 media/
    components/
        MediaList.tsx
        MediaItem.tsx
    hooks/
        use-media.tsx
    utils/
        media-utils.tsx
    page.tsx
```

For all the common files we simply use a `_common` folder. (PS: We can also use an alias for this folder to make importing easier)
Example:

```bash
app/
 _common/
    components/
        Title.tsx
        Button.tsx
    hooks/
        use-fetch.tsx
        use-auth.tsx
    utils/
        fetch-utils.tsx
        auth-utils.tsx
 media/
    hooks/
        use-media.tsx
    utils/
        media-utils.tsx
    page.tsx
 page.tsx
 layout.tsx
```
Because we use a underscore `_` in the folder name it will be ignored by the NextJS router. We can also use the 'lib' folder for this.

- Try to anticipate a working application but abstracting away common components in a set of reusable components. For example, the `media-list.tsx` component could be used as just a `list.tsx` component which injects a set of custom columns and rows in the form of props. This way the `list.tsx` component can be used in other parts of the application as well. This is just one example i'm sure there are more.

- Assume the test data comes from hooks. So you can generate a placeholder mock Hook that returns the data as resolving Promise witha timeout. This way you can test the components in isolation.

Example: `use-media.tsx`
```tsx
export default function useMedia() {
  const [data, setData] = useState([])
  useEffect(() => {
    setTimeout(() => {
      setData([{id: 1, name: 'Media 1'}, {id: 2, name: 'Media 2'}])
    }, 1000)
  }, [])
  return data
}
```

I hope this feedback is useful. I would like to see the code improved and I hope this feedback helps you with that. For more information my opinoins are based on this article: [https://sentry.io/answers/next-js-directory-organisation-best-practices/](https://sentry.io/answers/next-js-directory-organisation-best-practices/)
