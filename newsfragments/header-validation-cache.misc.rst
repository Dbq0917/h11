Sped up request/response header processing by memoizing header-name
validation and lower-casing. Header names that have already been seen (in
any casing) now take a fast dict-lookup path, while unseen or illegal names
still go through full validation, so error messages and protocol behavior
are unchanged.
