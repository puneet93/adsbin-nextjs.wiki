# Feedback Puneet

There are still some minor issue and some additional small additions that need to be made to the project. I will list them below.

- This is a repeated feedback about extending colors.
  Suggested:

```js
extend: {
    colors: {
        'adsbin-evergreens': '#415B41',
    }
}
```

Now I see you using a custom black color and the `text-black` class. This is a bad practice because it's not clear where the color is coming from. It's better to use the custom color name and keep the `text-black` class for the default black color.

The names of the colors should never be based on a certain element or component. See `green-text-btn` or `unpaid-bg` The color names should be based on the color itself. For example, the color `#415B41` should be named `adsbin-evergreens`. See the name in: https://colornamer.robertcooper.me/ and prefix it with `adsbin-` to avoid conflicts with other libraries.

- There is a list of grey tones that are all shorthanded but could be better extended in a range of tones. For example adsbin-grey-100, adsbin-grey-200, adsbin-grey-300, etc.
  current config in tailwind.config.js:

```js
  'A0A': '#A0A0A0',
  '959': '#959393',
  '818': '#818181',
  'AAA': '#AAAAAA',
  '920': '#920909',
  '8C8': '#8C8C8C',
  'A6A': '#A6A6A6',
  'border-btn': '#AEADAD',
  'gray-light': '#ECECEC',
```

suggested:

```js
'adsbin-grey': {
    100: '#ECECEC', // gray-light
    200: '#AEADAD', // border-btn
    300: '#AAAAAA', // AAA
    400: '#A6A6A6', // A6A
    500: '#A0A0A0', // A0A
    600: '#8C8C8C', // 8C8
    700: '#959393', // 959
    800: '#818181', // 818
    900: '#920909', // 920
},

```

This should also involve changing the classes in the codebase to use the new color names.

- The Sidebar component is now named `layoutSidebar.tsx` and it's included in every page except the auth pages. Can we not better organize the project to use a route grouping with a layout that includes the sidebar? This way we can avoid repeating the sidebar in every page. More information about this can be found in the [Next.js documentation](https://nextjs.org/docs/app/building-your-application/routing/route-groups#convention).
- We want to use the modal component also for an educational popup per page to explain what to expect. We know the modal component is already there so could you add an example of such an educational popup on for example the dashboard page? I will add a image reference in the Figma file. See on the Dashboard page in the Figma file.
- Same goes for a ad preview on the campaign page to show the user what the ad will look like on the unit. Could you add an example of this on the campaign page? I will add a image reference in the Figma file.
- I included a small table section under the selected location on the campaign page. Could you add this table to the campaign page? I will add a image reference in the Figma file.

With these changes I will be happy with the end-result. Some minor tweaks and additions and we should be done.