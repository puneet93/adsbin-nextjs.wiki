# Feedback Punheet 06-01-2025

There are still some issues:

- If components are only used in one route the should be in the components folder of that route. Now they seem to be shared but a component like `NameMedia.tsx' is only used in the media route. Same goes for example `BrochureForm.tsx` is used only in the brochure route. Why not have a separate folder for these components in the route folder `brochure/components/BrochureForm.tsx`?

- Still some components seem to be having some Capitalization issues. For example, `fileDetailIte Scms.tsx` should be `FileDetailItems.tsx`.

- Can you prevent the use of the 'any' type? It is better to use a more specific type or interface. Specially when the types are known.

I rather see that you take the time a deliver it neat and clean than to rush it. I know you can do better. Keep up the good work!