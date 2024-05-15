The refactoring addresses a number of issues found when trying to add display of an optional subtitle line:
- The book card (and other cards) width and height are passed as props
  - This can (and does) cause incosistencies, where various card containers use different values. For example book cards currently have slightly different size on the home and library pages.
- The height of the card does not reflect the actual card height. the bottom book details use absolute positioning outside the card area.
  - This requires complex layout computation that also happens outside the card, to make the card containers have the correct height to display both the card image and the details below.
- `sizeMultiplier` is used *many* times in each of the cards. 
  - Wherever some size attribute is set, it is multiplied by `sizeMultiplier`. This clutters the code quite a bit.
  - The `sizeMultiplier` is computed differently in each of the cards, although it could be obtained centrally from the user store.
- `bookCoverAspectRatio` is passed as prop
  - There's no need, it's available from the store.

The following bookshelf fixes and refactoring were implemented:
- The height and width of bookshelf cards is now determined by default inside the card
  - The height of the card graphics (cover image or material icon) has a default.
  - All other properties are computed.
  - the card computed height now includes the bottom description if it has one.