## Accessible Autocomplete

We are using [alphagov’s Accessible Autocomplete](https://www.npmjs.com/package/accessible-autocomplete) component in the form to allow the user to choose from a list of Local Authorities. Accessible Autocomplete is an accessible JavaScript autocomplete maintained by GDS team as a standalone component (not part of govuk-frontend). The list of Local Authorities displayed inside this component is fetched from [PDP](https://www.planning.data.gov.uk/dataset/local-authority).

This component supports React v15.5.4 and it has not been fully tested with later versions of React. Currently the component is causing warnings to be displayed in the console which is a [known issue](https://github.com/alphagov/accessible-autocomplete/issues/280).

A limitation of this component is that it only offers an onConfirm prop which allows to handle side effects when an option from the list is selected. Ideally we would need to handle side effects whenever the text value of the input changes (for instance when an option is selected and then the user deletes characters from the input we might want to reset the state to be “”). 

Because of this limitation and because the package might not support newer versions of React we recommend to replace this component for the next SOW.

## Navigation 

The component/pattern we are using for the side navbar is not part of GDS yet but [it is in their backlog](https://github.com/orgs/alphagov/projects/43/views/1?pane=issue&itemId=10865765&sortedBy%5Bdirection%5D=desc&sortedBy%5BcolumnId%5D=Labels) and there is an [ongoing discussion about the work needed to add this to GDS](https://github.com/alphagov/govuk-design-system/discussions/2376).