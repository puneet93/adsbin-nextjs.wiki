# Feedback Punheet 9 feb

I will quickly go from screen to screen and give feedback on the design and the
content of the screens.

## Dashboard Screen
- The 'See more' button seems to big in this screen. I
suggest making it `text-sm` or even `text-xs`. It should deep-link to the
Statistics screen. Should be the same size in all screens.
- Quick links should redirect to the correct pages. The `Start new Campaign` should link to the start new campaign page. The `Upload media` should link to the media upload page. And the `Approve media` should link to the media approval page.

## Media Screen
- The `Start new Campaign` Should link to the start new campaign page.

## Earnings Page
- In the graph there are multiple grey vertical lines on
certain dates. Why is there an irregular spacing between vertical bars around
5th of feb and the 6th of feb? These both have vertical lines while it looks
before that it always skips a day. [See screenshot](https://www.dropbox.com/scl/fi/s7qnk1gtygacj55sz60jb/Screenshot-2025-02-09-at-14.00.48.png?rlkey=hs5zma4ufdecrjr7psskh6ioe&st=hd1ks4ul&dl=0)
- Can this Graph show just one line of the earnings? The other lines are not representative of the earnings. See Figma for the design.

## Campaigns overview page

- I think the status blocks can be slightly smaller to be more in line with the
preview and the actions button. `text-xs` and icon around 16px which would be `w-4 h-4`.

## New Campaign page 1

- The Wizard stepper component changed. If a step is
already completed it should stay green. See Figma. - The redesigned Wizard
Stepper can be found on `Campaign Step 2` in Figma. - The language selection in
all the pages should ressemble the flag and language as in page `Campaign Step
1` in Figma. Other design can go.

## New Campaign page 5

- After the Go to Checkout and the payment has succeeded, the user should be redirected to the campaign overview page.
