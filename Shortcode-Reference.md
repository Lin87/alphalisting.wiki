# Shortcode reference
AlphaListing includes a shortcode so you can render the directory without editing templates. The simplest usage outputs the default page listing:
```
[alphalisting]
```

## Displaying different content types
- Specific post type:
```
[alphalisting display="posts" post-type="post"]
```
- Filter posts by taxonomy and term:
```
[alphalisting display="posts" post-type="post" taxonomy="category" terms="my-term-slug"]
```
- Show only child pages of a specific page:
```
[alphalisting display="posts" post-type="page" parent-post="24"]
```
- Include descendants of any depth for a page:
```
[alphalisting display="posts" post-type="page" parent-post="24" get-all-children="yes"]
```
- Display taxonomy terms instead of posts:
```
[alphalisting display="terms" taxonomy="category"]
```
- Limit taxonomy terms to a branch of the tree:
```
[alphalisting display="terms" taxonomy="category" parent-term="42"]
[alphalisting display="terms" taxonomy="category" parent-term="42" get-all-children="yes"]
```

## Customizing the alphabet
- Override the alphabet:
```
[alphalisting display="posts" alphabet="Aa,Bb,Cc,Dd,Ee,Ff,Gg,Hh,Ii,Jj,Kk,Ll,Mm,Nn,Oo,Pp,Qq,Rr,Ss,Tt,Uu,Vv,Ww,Xx,Yy,Zz"]
```
- Append numbers to the alphabet:
```
[alphalisting display="posts" numbers="after"]
```
- Prepend numbers before the alphabet:
```
[alphalisting display="posts" numbers="before"]
```
- Group all numeric items together:
```
[alphalisting numbers="after" group-numbers="yes"]
```
- Create grouped ranges of letters:
```
[alphalisting grouping="3"]
```

All shortcode arguments are optional—omit any attributes you do not need.