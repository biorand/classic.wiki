# RE 1 cutscene flow chart

Source: https://gamefaqs.gamespot.com/boards/198462-resident-evil-directors-cut/57899736

```mermaid
graph TD
    A(Master of Unlocking) --> Ea
    A --> Ca[1F Dining Room] --> D
    A --> Cb[1F Gallery] --> D
    A --> Cc[2F East Corridor] --> D
    D(It's Forrest!) --> G(There's a page missing) --> L
    Ea[Get chemical] --> F(You don't have a weapon) --> H
    Ea --> B(Jill Sandwich) --> F
    H[Yawn Poison] --> I
    H --> K
    I[V-JOLT] --> M
    K(What the hell is this?) --> M
    L(WHAT ABOUT MY FAMILY!) --> M
    M(Now I've done it!) --> N
    M --> O
    N(I found something.) --> P
    O("Tell my family (lab)") --> Tb
    O --> W
    P(I can go first)
    P --> |Yes,Yes| Pa[Follow Immediately] --> S
    P --> |Yes,No| Pb[Backtrack] --> Q
    P --> |No,Yes| O
    P --> |No,No| Pa
    P --> |Yes,No| Pa
    Q("Tell my family (cave)") --> Tb
    Q --> W
    S(Barry knocks out Wesker) --> Ta
    S --> X
    Ta[Save Chris] --> Z
    Tb[Save Chris] --> Y
    W(Bad Ending)
    X(Barry Ending)
    Y(Chris Ending)
    Z(Best Ending)
```