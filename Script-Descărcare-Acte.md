Înainte să rulezi script-ul de mai jos asigură-te că:

- ai clonat codul-sursă `git pull https://github.com/pyl1b/legislatie-just-ro-parser.git`;
- directorul curent e `legislatie-just-ro-parser`;
- ai creat un environment `python -m venv venv`
- ai instalat pachetul în environment
    ```bash
    call "venv\Scripts\activate.bat"
    python -m pip install -e .[orjson]
    ```
- ai creat un director numit `playground` în `legislatie-just-ro-parser`.

Script-ul descarcă fișierele html în `Path.home() / ".leropa"` (`C:/Users/User/.leropa` în Windows),
apoi extrage conținutul fiecărui fișier html în `playground/current`.

```bash
@echo off

call "venv\Scripts\activate.bat"

@REM Legile civile
set CODUL_CIVIL_L_287_2009=288566
set CODUL_PROC_CIVIL_L_134_2010=140271
set L_71_2011_APLICARE=298786

@REM Legile penale
set CODUL_PENAL_L_286_2009=109855
set CODUL_FISCAL_L_227_2015=298836

@REM Legile administrative
set CODUL_ADMIN=300038
set LEGEA_554_2004_CONTENCIOS_ADM=57426

@REM Legile proprietatii
set LEGEA_18_1996=1459
set LEGEA_1_2000=20557
set LEGEA_10_2001=26680
set LEGEA_247_2005=63447
set LEGEA_165_2013=147937
set LEGEA_169_1997=11908
set REGULAMENT_COMISII=155833
set HG_250_2007_APLIC_L10=80860
set HG_401_2013_APLIC_L165=155734
set ORD_51_2025_REG_AGR=298327
set DECIZIA_19_2021_ICCJ=241972

@REM Cadastru
set LEGEA_7_1996=69491
set LEGEA_267_GEODEZ=290148
set HG_1288_2012=267292
set HG_294_2015_PNCCF=167731
set ORD_1_2020_SISTEMATIC=292667
set ORD_600_2023_REG=282771
set ORD_1764_2019_TERMENE=214864
set ORD_16_2019_TARIFE=209916
set ORD_107_2010_AUT=225652
set ORD_1445_2016_ORGANIGRAMA=184065
set ORD_819_2016_ALOC_SUME=300179

@REM Constructii, urbanism
set LEGEA_50_1996=1515
set LEGEA_350_1996=29453
set HG_525_1996_REG_GEN_URB=9499
set ORD_839_2009_NORME_L50=259096

@REM Alte acte normative
set LEGEA_196_2018_ASOC_PROP=203233
set LEGEA_114_1996_LOCUINTEI=257270
set LEGEA_200_2004=52433
set LEGEA_53_2003_CODUL_MUNCII=128647
set LEGEA_98_2016_ACHIZ_PUB=178667
set LEGEA_123_2012_GAZE_EL=139677
set LEGEA_107_1996_APELOR=8565
set OUG_43_1997_DRUMURI=15060
set LEGEA_255_2010_EXPROP=124540
SET HG_53_2011_NORME_L255=153479

@REM Imbunatatiri funciare
set LEGEA_138_2004_ANIF=102329
set ORD_227_2006_ANIF=70513
set ORD_1056_2018=201043

set OUTPUT_DIR=playground\current
setlocal enabledelayedexpansion
for %%v in (
    LEGEA_18_1996
    LEGEA_1_2000
    LEGEA_10_2001
    LEGEA_247_2005
    LEGEA_165_2013
    LEGEA_169_1997
    REGULAMENT_COMISII
    HG_250_2007_APLIC_L10
    HG_401_2013_APLIC_L165
    ORD_51_2025_REG_AGR
    DECIZIA_19_2021_ICCJ
    LEGEA_7_1996
    LEGEA_267_GEODEZ
    HG_1288_2012
    HG_294_2015_PNCCF
    ORD_1_2020_SISTEMATIC
    ORD_600_2023_REG
    ORD_1764_2019_TERMENE
    ORD_16_2019_TARIFE
    ORD_107_2010_AUT
    ORD_1445_2016_ORGANIGRAMA
    ORD_819_2016_ALOC_SUME
    LEGEA_50_1996
    LEGEA_350_1996
    HG_525_1996_REG_GEN_URB
    ORD_839_2009_NORME_L50
    LEGEA_196_2018_ASOC_PROP
    LEGEA_114_1996_LOCUINTEI
    LEGEA_200_2004
    LEGEA_53_2003_CODUL_MUNCII
    LEGEA_98_2016_ACHIZ_PUB
    LEGEA_123_2012_GAZE_EL
    LEGEA_107_1996_APELOR
    OUG_43_1997_DRUMURI
    LEGEA_255_2010_EXPROP
    HG_53_2011_NORME_L255
    LEGEA_138_2004_ANIF
    ORD_227_2006_ANIF
    ORD_1056_2018
) do (
    echo ======================================================
    echo Retrieving !%%v!
    echo ======================================================
    python -m leropa convert !%%v! --format yaml --output %OUTPUT_DIR%
)
endlocal

@echo on
```