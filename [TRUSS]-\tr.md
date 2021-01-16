# Trusses or raised track in GSTP

![Trusses](https://images.squarespace-cdn.com/content/v1/557a41eee4b03c2094a0ae63/1454599431836-K3LS9NRKSF9LERJ7UP8Q/ke17ZwdGBToddI8pDm48kNHvhloqOTO1-aalCaG0uYl7gQa3H78H3Y0txjaiv_0fDoOvxcdMmMKkDsyUqMSsMWxHk725yiiHCCLfrh8O1z4YTzHvnKhyp6Da-NYroOW3ZGjoBKy3azqku80C789l0p5uBJOnOmCWBN4JfYsIDySvxi0Z_Rky85yV3du1ZRzFLzv3-nJYWXEEnOrtGZYZvA/IMAG0074.jpg?format=2500w)
[Image Credit](https://www.midsouthlivesteamers.com/track-layout)  
To avoid confusion, this track is not a scale bridge. It is meant to be used in a steaming bay for maintenance and testing.
This type of track comes in 64u lengths up to 1024u. It is only available in the grid aligned straight (04). Curves are not planned yet but may come eventually.

On the transfer table, bodygroups respond like this in hammer:  
0 N0 S0  
1 N1 S0  
2 N2 S0  
3 N0 S1  
4 N1 S1  
5 N2 S1  
6 N0 S2  
7 N1 S2  
8 N2 S2  




tr\  
> transfer_table_512  
>  
> 04\  
> > 64  
> > 128  
> > 256  
> > 512  
> > 1024  
> > stop (End of track)  
> > transition (From truss to transfer table)  