# Adding event to buckets #
Bucket: events with charge

Events needs to be associated to bucket
1 event can be in several buckets
1 event in two different buckets has different charges
1 event can only be associated to a bucket that is open. Trying to associate to an closed or processsing bucket will create a new bucket for the period (if it doesn't exist)

## Process to select bucket for an event ##
1. Company bucket
2. User bucket
3. Infrastructure bucket
Based on types for all elements


# Bucket lifecycle #
Open
Processing
Closed
