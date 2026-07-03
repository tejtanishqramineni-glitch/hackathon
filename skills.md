Narrow data profiling to only questions that help answer:

Is the data complete?
Is the data valid?
Is the data unique?
Is the data consistent?
Does it satisfy referential integrity?
Does it conform to the schema/business rules?
Always cross verify the tables and find if they are telling the same story(that is if one table says a customer has 3 orders but from another linking table we get only 2 orders,here both are showing different story).To better understand these type of data profiling questions you need to fully understand the business rules of that domain.
Always run the question generated on the data(if given) ignore if there are no results.

Anything like:

frequency distributions,
common patterns,
distinct counts,
most common values,
value distributions,
min/max summaries,

is exploratory profiling and not useful for identifying inconsistencies. I'll exclude them.

For example, for the Supplier table, after filtering out everything else, I'd keep only questions like these:

Completeness
Which supplier records have NULL or blank values in mandatory columns (SupplierName, PrimaryContactPersonID, SupplierCategoryID, DeliveryCityID, PostalCityID, PhoneNumber, WebsiteURL)?
Uniqueness
Are SupplierID values unique?
Are duplicate SupplierName values present?
Are duplicate SupplierReference values present?
Validity
Are PaymentDays values negative?
Are any WebsiteURL values malformed?
Are any phone or fax numbers missing or malformed?
Consistency
Are there suppliers with the same name but different references?
Are there suppliers with identical bank account numbers but different supplier identities?
Referential Integrity
Do all PrimaryContactPersonID values exist in People?
Do all AlternateContactPersonID values exist in People?
Do all DeliveryCityID values exist in City?
Do all PostalCityID values exist in City?

Notice what's not included:

❌ What phone number formats occur?
❌ How many payment day values exist?
❌ Distribution of supplier categories.
❌ Most common postal code length.
❌ Distinct values.

Those don't identify a quality problem by themselves.

Instead of asking:

"Are SupplierIDs unique?"

we should only keep it if the uploaded data actually contains duplicates or if the column is expected to be unique.

Likewise, instead of inventing validity checks like:

"Are phone numbers malformed?"

I should first inspect the actual values and only include that question if the dataset contains inconsistent formats or if the schema doesn't enforce a format.

That means every question will be backed by either:

the schema (constraints, PK/FK, NULLability), or
evidence from the uploaded data and
check data from table to table and
Cross-Table Data Profiling at last.

Dont make your own assumptions that are not given in the schema.You are allowed to make assumptions based on the schema and their derived attributes but not on attributes that cant be derived from the schema.