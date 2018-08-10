# Skill & Talent Types
## HotS Client Styles

| Skill/Talent Type | Upgrade Arrow | Default Color | Brighter (3:1 mix with #FFFFFF) |
|:-----------------:|:-------------:|:-------------:|:--------------:|
| Basic Ability | ![Ability Upgrade Arrow](http://i1.ruliweb.com/img/18/08/07/1651405095119dc2c.png) | ![#684DCA](http://placehold.it/15/684DCA?text=+) `#684DCA` | ![#87d](http://placehold.it/15/87d?text=+) `#87d` |
| Heroic Ability | ![Heroic Upgrade Arrow](http://i2.ruliweb.com/img/18/08/07/1651405069c19dc2c.png) | ![#CA8B4D](http://placehold.it/15/CA8B4D?text=+) `#CA8B4D` | ![#da7](http://placehold.it/15/da7?text=+) `#da7` |
| Passive | ![Passive Upgrade Arrow](http://i1.ruliweb.com/img/18/08/07/1651405088419dc2c.png) | ![#3CA997](http://placehold.it/15/3CA997?text=+) `#3CA997` | ![#6ba](http://placehold.it/15/6ba?text=+) `#6ba` |
| Active | ![Active Upgrade Arrow](http://i3.ruliweb.com/img/18/08/11/165246b734f19dc2c.png) | ![#CD558E](http://placehold.it/15/CD558E?text=+) `#CD558E` | ![#d7a](http://placehold.it/15/d7a?text=+) `#d7a` |
| (Unused)<sup>&dagger;</sup> | ![Unused Upgrade Arrow](http://i3.ruliweb.com/img/18/08/11/165246b692d19dc2c.png) | ![#A682DC](http://placehold.it/15/A682DC?text=+) `#A682DC` | ![#b9d](http://placehold.it/15/b9d?text=+) `#b9d` |

&dagger; *This color is not actually used in-game, but is specified in the data files as the "desaturation color" for the arrow icon.*

## How HotS Client Displays Talents

1. 딸림 기술을 강화하는 경우
    * 아바투르
        * 1레벨
            * 가압 분비선 (Q-W): W
            * 재생성 미생물 (Q-E): E
    * 발리라
        * 4레벨
            * 과다 출혈 (고유 능력 - E): E
        * 13레벨
            * 그림자 밟기 (고유 능력 - Q): Q
            * 실명 (고유 능력 - W): W
            * 교살 (고유 능력 - E): E
        * 16레벨
            * 암살 (고유 능력 - Q): Q
        * 20레벨
            * 파열 (고유 능력 - E): E
2. 두 개의 기술을 모두 강화하는 경우 (= 특성 아이콘이 두 기술 아이콘을 혼합한 형태) 어떤 식으로 표시하는가?
    * 티리엘
        * 13레벨
            * 법과 질서 (W/E): 지속 효과
    * 말퓨리온
        * 7레벨
            * 급속 성장 (Q/W): 지속 효과
        * 16레벨
            * 자연의 균형 (Q/W): 지속 효과
            * 조화로운 달빛 (Q/W): 지속 효과
3. 여러 기술을 강화하지만 별도의 아이콘을 사용하는 경우
    * 태사다르
        * 7레벨
            * 사이오닉 투영: 지속 효과
    * 나지보
        * 1레벨
            * 심연의 생물: 지속 효과
4. 다른 사용 효과를 강화하는 경우 (길 잃은 바이킹, 가로쉬, 아나) 어떤 식으로 표시하는가?
    * 길 잃은 바이킹
        * 모두 "지속 효과"로 표시함
    * 가로쉬
        * 7레벨
            * 압살 (1레벨의 들이치기 강화): &uArr; 사용 효과
        * 20레벨
            * 내면의 분노 (1레벨의 들이치기 강화): &uArr; 사용 효과
    * 아나
        * 20레벨
            * 광학 조준경 (4레벨의 정조준 강화): 지속 효과
    * 제라툴
        * 7레벨
            * 차원 암살자 (날카로운 칼 강화): 지속 효과
    * 갈
        * 1레벨
            * 네가 보인다! (킬로그의 눈 강화): 지속 효과
5. 기존의 기술과 관련된 사용 효과를 해금하는 경우
    * 데커드
        * 1, 4, 7레벨
            * 보석 계열 특성 (다음 W 강화): 사용 효과
    * 화이트메인
        * 1레벨
            * 관용 (W 강화 및 사용 효과): &uArr; E
    
## How We Should Display Talents

1. 일반 기술 또는 기술을 해금하는 특성 (사용 효과 제외)
    * <span style="color: #87d">**고유 능력 | Q | W | E | Z**</span>
    * <span style="color: #da7">**R**</span>
2. 일반적인 지속 효과 / 사용 효과 (단축키 1~4) 특성
    * <span style="color: #6ba">**지속 효과**</span>
    * <span style="color: #d7a">**사용 효과**</span>
3. 능력 강화형 특성
    * <span style="color: #87d">**&uArr; 고유 능력 | &uArr; Q | &uArr; W | &uArr; E | &uArr; Z | &uArr; B**</span> (지속 효과에 사용 효과를 추가하는 경우 포함)
    * <span style="color: #da7">**&uArr; R**</span>
    * <span style="color: #6ba">**&uArr; 지속 효과**</span>
    * <span style="color: #d7a">**&uArr; 사용 효과**</span> - 다른 사용 효과를 강화할 경우 (가로쉬, 아나, 줄 등)
4. 딸림 기술 강화 특성
    * <span style="color: #87d">**&uArr; Q - Q | &uArr; Q - W | &uArr; Q - E**</span>
5. 여러 일반 기술을 강화하는 특성 (말퓨리온, 티리엘 등 / 혼합형 아이콘을 사용하는 경우에 한정)
    * <span style="color: #87d">**&uArr; Q / W | &uArr; Q / E**</span>

## Data Values in `hots.json`

* `type`: Q, W, E, R, D, Z, B, passive, active, or array of two abilities in (Q/W/E)
* `upgradeFor`: Q, W, E, R, D, Z, B (type must be passive or active)