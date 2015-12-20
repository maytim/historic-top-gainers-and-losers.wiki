Here is a quick tutorial on how to use the library!

First to create a sector object you need to pass in a dictionary that uses industry IDs as keys and the appropriate industry name as the value (this is according to Yahoo Finance structure found [here](https://biz.yahoo.com/ic/ind_index.html)).

Here is what the healthcare sector of industries would look like according to Yahoo Finance:
```python
healthcare = {
        510:'Drug Manufacturers - Major',
        511:'Drug Manufacturers - Other',
        512:'Drugs - Generic',
        513:'Drug Delivery',
        514:'Drug Related Products',
        515:'Biotechnology',
        516:'Diagnostic Substances',
        520:'Medical Instruments & Supplies',
        521:'Medical Appliances & Equipment',
        522:'Health Care Plans',
        523:'Long-term Care Facilities',
        524:'Hospitals',
        525:'Medical Laboratories & Research',
        526:'Home Health Care',
        527:'Medical Practitioners',
        528:'Specialized Health Services'
    }
```

Here is an example of using the methods to retrieve the top 5 gainers and top 5 losers.

```python
test = {
        510:'Drug Manufacturers - Major',
        511:'Drug Manufacturers - Other'
}

dataset = sector(test,'2009-01-01','2009-12-31')
top_5_gainers = dataset.get_gainers('2009-10-08',5)
top_5_losers = dataset.get_losers('2009-10-08',5)
print(str(top_5_gainers))
print(str(top_5_losers))
```

Output:
```python
[(Decimal('11.63'), ['PTX']), (Decimal('10.94'), ['TXMD']), (Decimal('10.00'), ['ACUS']), (Decimal('9.60'), ['PHARMAID.BO']), (Decimal('8.71'), ['ANP.AX'])]
[(Decimal('-13.77'), ['SANJIVIN.BO']), (Decimal('-11.11'), ['ELTP']), (Decimal('-8.57'), ['ALQA']), (Decimal('-8.16'), ['CTI.L']), (Decimal('-7.65'), ['BNVIQ'])]
```