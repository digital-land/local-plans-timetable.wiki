We currently don't do any specific validation of data before the form edit journey or displaying the data in the visualisation. It's assumed that data meets the [data standard](https://digital-land.github.io/specification/specification/development-plan/) and, apart from some handling in the visualisation, it is broadly assumed that data follows our validation rules present in the create journey. This page details some considerations moving forward about how we handle data validity within our tools.

## Meeting the data standard

It's important to note that LPAs aren't required to use the tools in this repo, these tools are intended to raise the floor and help lower digital maturity LPAs meet the data standard. The only requirement of LPAs is that they meet the data standard, whether they use our tools or develop their own is up to them.

This means that the tools we produce can go beyond aligning to the data standard and we can "suggest" how we believe the data should be created. This could mean validations on fields and ensuring that there are no missing events etc.

## The potential approach

We've discussed the idea of adding to the [PDP publishing service](https://publish.planning.data.gov.uk/) to support the validation of the data being produced by our form. The validation we add to this service can be made to match the validation we apply to data created with our form. We can then set the expectations that if an LPA uses our tools (whether that's the form or the visualisation), they must meet our validation requirements as well as the data standard.

If an LPA wants to do something different (as long as it aligns with the data standard), they'll need to handle that themselves. This takes the onus of us for supporting editing or visualisation that doesn't align with how we create it.

## Caveats

One thing to consider is what the validation in the publishing service is meant to represent. The above approach would mean our validation in this service represents the "gold standard" of how we want the data to look. However, if this validation is what's used when the PDP collects the data, LPAs would be required to meet those standards regardless of whether they use our tools, meaninging that creating their own tools would not allow them to implement different validation rules (unless those rules were stricter than whatever we specify).