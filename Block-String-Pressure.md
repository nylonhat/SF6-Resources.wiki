```mermaid
flowchart LR;
  stmp[st.MP] --> |hit| crmpcombo[cr.MP xx MK SBK];
  stmp[st.MP] --> |counter hit| bhp[b.HP xx ss.LK xx MK SBK];
  stmp --> blocked[blocked] --> |frame trap| stlp[st.LP];
  stlp --> |gap| crmk[cr.MK];
  crmk --> |st.LP counter hit confirm|mksbk2[MK SBK];
  crmk --> hpfb[HP FB];
  crmk --> dr[xx drive rush - take another turn]
  stlp --> |frame trap| odlegs[OD Legs];
  blocked --> |gap| crmp[cr.MP] --> spacetrap[space trap];
  blocked --> |gap| walk[walk up - take another turn] 
```

```mermaid
flowchart LR;
  crlk[cr.LK > cr.LP] --> |hit| stlpcombo[st.LP xx LK SBK];
  crlk--> blocked[blocked] --> |frame trap| stlp[st.LP];
  stlp --> |gap| crmk[cr.MK];
  crmk --> |st.LP counter hit confirm|mksbk2[MK SBK];
  crmk --> hpfb[HP FB];
  crmk --> dr[xx drive rush - take another turn]
  stlp --> |frame trap| odlegs[OD Legs];
  blocked --> |gap| crmp[cr.MP] --> spacetrap[space trap];
  crmp[cr.MP] --> |cr.LP counter hit confirm| mksbk[MK SBK];
  blocked --> |gap| walk[walk up - take another turn] 
```