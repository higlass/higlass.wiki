#### Gene annotations

How do we display gene annotations? Each gene can have multiple isoforms (combinations of exons and introns). These isoforms can overlap or they can be located on distant regions (even different chromosomes).

```
chr1    367658  368597  OR4F16  2       +       NM_001005277    81399   protein-coding  olfactory receptor family 4 subfamily F member 16       367658  368597  367658, 368597,
chr1    621095  622034  OR4F16  2       -       NM_001005277    81399   protein-coding  olfactory receptor family 4 subfamily F member 16       621095  622034  621095, 622034,
chr5    180794287       180795226       OR4F16  2       +       NM_001005277    81399   protein-coding  olfactory receptor family 4 subfamily F member 16       180794287       180795226       180794287,      180795226,
```

The strategy we try to adopt is to display unions of all overlapping transcripts.