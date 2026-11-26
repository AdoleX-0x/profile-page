# Profile Page Notes

## Spacing log (margin vs padding)

- **body `margin: 0 auto` with `max-width: 600px`:** margin, because auto margins split the leftover space on both sides and centre the column. It sits outside the content.
- **body `margin-top: 50px`:** margin, because it's the gap between the top of the window and my content. It comes after the shorthand, so it overrides only the top value.
- **`.card` margin-top/bottom 20px:** margin, because it separates one card from the next. Two touching margins collapse, so the gap measured 20px, not 40px.
- **`.card` padding (top/bottom 5px, left/right 20px):** padding, because it keeps the text away from the card's edge and the card's background colour shows in that space.
- **`.h2cardtitle` margin-top 15px / margin-bottom 10px:** margin, because it separates the heading from what's above and below it.
- **`.bioheader` margin-top 10px:** margin, because it's the gap between two separate elements, the photo and my name.
- **`.skilllist` padding-left 20px:** padding, because the bullets are drawn inside the list's own box. Without that space they'd be cut off.
- **`.linklist` padding-left 0:** the Links list has no bullets, so it needs no indent and the links line up with the heading.
- **`.skilllist li` and `.linklist li` margin-top/bottom 10px:** margin, because it separates list items from each other. It sits on the `li`, not the `a`.
- **`.footer` margin-top 40px:** margin, because it's the space between the last card and the footer text. [check]
- **Photo border:** a teal ring, with `box-sizing: border-box` so the 150px width includes the border. [check]

## What tripped me up

1. **`margin: 0 auto` means two values, not "zero everywhere".** The first value is top and bottom, and the second is left and right. Auto only centres when the element has a `max-width` or `width`.
2. **Order of rules matters.** My `margin-top: 50px` worked because it came after the `margin` shorthand. Before it, the shorthand would have reset it to 0.
3. **A selector must match the tag exactly.** My CSS targeted `.Links h3`, but the HTML used `h2`, so the rule did nothing and the Links heading looked different.
4. **The list indent was the browser's default, not my code.** `ul` has about 40px of left padding built in. My `padding-right: 20px` did nothing, and I only saw this by removing it.
5. **Margin collapsing.** I expected a 40px gap between cards (20 + 20) but got 20px, because vertical margins between neighbours merge.
6. **Vertical margin doesn't work on inline elements.** `margin-top` and `margin-bottom` on the `a` did nothing. I moved the spacing to the `li`, which is a block.
7. **Inheritance and direct rules.** A rule written directly on an element beats a value inherited from its parent. `text-align: center` on the body was struck through on the cards, and the teal colour on the `ul` didn't reach the links because the links had their own colour.
8. **Underlines can't be removed by a child.** The underline set on the `ul` kept showing, so I moved it to the link itself.
9. **`::marker` must be attached to the `li`.** Written nested inside the `li` block, with a space, it matched nothing. It only accepts a few properties, such as colour and font-size, and ignores margin.
10. **Specificity and order for links.** All links pointed to `#`, so clicking one made all three "visited", and the visited colour overrode hover. The fix was the order link, visited, hover, active (LVHA).
11. **`box-sizing: border-box`.** My photo shrank when I switched, because the border was now counted inside the 150px instead of added outside it. `object-fit: cover` stops the photo being squashed when the box shape differs from the image.
12. **Typos and small slips.** A broken Google Fonts link (a missing part of the hostname) meant Inter never loaded, and I once deleted `border-radius` and `text-align` from `.card` by accident.
13. **Unsaved files.** A dot on a tab means it's unsaved, and the browser doesn't show those changes until I press Cmd+S.