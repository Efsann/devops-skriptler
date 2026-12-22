# Dərs 7 — Git və GitHub

**Tələbə**  Efşan Sətiyev  ·  **Fənn**  DevOps

[Tam PDF hesabatını aç](Ders7_Efsan_Satiyev.pdf) · [Əmrlərin mətn çıxışları və görüntüləri](screenshots/)

Dərs 5-in üç Bash skriptini Git-ə əlavə etdim, bir sətri dəyişdim və iki səhvi geri qaytardım. Sonra mövcud GitHub repozitoriyasında beş skripti və onların istifadə qaydasını yoxladım.

## Bash skriptləri

| Fayl | Təyinatı |
| --- | --- |
| [`haqqimda.sh`](haqqimda.sh) | İstifadəçi adını, serverin adını və tarixi göstərir. |
| [`yedek.sh`](yedek.sh) | Cari qovluqdakı Bash skriptlərini tarixli .tar.gz arxivinə yığır. |
| [`yoxla.sh`](yoxla.sh) | cron xidmətinin aktiv olub-olmadığını yoxlayır. |
| [`vaxt.sh`](vaxt.sh) | Tarixi və serverin nə qədər vaxtdır işlədiyini göstərir. |
| [`disk.sh`](disk.sh) | Kök fayl sistemində istifadə olunan və boş yeri göstərir. |

**Mündəricat**  [1. Git-in qurulması](#merhele-1) · [2. Repozitoriya və .gitignore](#merhele-2) · [3. İlk commit](#merhele-3) · [4. Dəyişikliklərin izlənməsi](#merhele-4) · [5. Səhvin geri qaytarılması](#merhele-5) · [6. GitHub-a yükləmə](#merhele-6) · [7. Pull və clone](#merhele-7)

> 01–11-də Ubuntu VM-də SSH ilə icra edilmiş əmrlərin sessiyadan köçürülmüş çıxışları, 12 və 14–16-da Windows Git Bash qeydləri göstərilir. Bunlar qeydlərin brauzer görüntüləridir. 13-cü görüntü birbaşa GitHub səhifəsindən götürülüb.

<a id="merhele-1"></a>

## 1. Git-in qurulması

Git versiyası 2.43.0 idi. Daimi ayarları qorumaq üçün bu sessiyada GIT_CONFIG_GLOBAL dəyişənini ~/devops-skriptler/.git/ders7-lab/gitconfig faylına yönəltdim.

**01 · Git versiyası və sessiya üçün seçilən ayarlar**

```bash
cd ~/devops-skriptler
lab="$PWD/.git/ders7-lab"
mkdir ""
export GIT_CONFIG_GLOBAL="$lab/gitconfig"
git --version
git config --global user.name "Efşan Sətiyev"
git config --global user.email "139177436+Efsann@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global core.editor nano
git config --list
```

[Mətn çıxışı](screenshots/01.txt)

![01 — Git versiyası və sessiya üçün seçilən ayarlar](screenshots/01.jpg)

### Sual 1. --global parametri nə deməkdir və bu ayarlar hansı fayla yazılır?

--global ayarı həmin istifadəçinin bütün repozitoriyalarına tətbiq edir. Adətən bu dəyərlər ~/.gitconfig faylına yazılır. Bu işdə GIT_CONFIG_GLOBAL ilə ayrıca fayl seçdim ki, digər layihələrin ayarları dəyişməsin.

### Sual 2. user.email-ə niyə GitHub hesabınızdakı e-poçtu yazmalısınız?

GitHub commit müəllifini e-poçt ünvanına görə hesabla əlaqələndirir. Əvvəlki commit-lərdə də işlənən GitHub noreply ünvanını seçdim. Beləliklə, şəxsi ünvanımı yeni commit-lərdə paylaşmadım.

<a id="merhele-2"></a>

## 2. Repozitoriya və .gitignore

Əsas repozitoriyanın tarixçəsini qorumaq üçün git init və bərpa sınaqlarını onun daxilində ayrıca praktika qovluğunda apardım. Üç skriptin də icra icazəsi var idi.

**02 · Skriptlərin köçürülməsi, git init və icra icazələri**

```bash
mkdir .git/ders7-lab/praktika
cd .git/ders7-lab/praktika
cp ~/devops-skriptler/{haqqimda,yedek,yoxla}.sh .
git init
ls -a
ls -l *.sh
```

[Mətn çıxışı](screenshots/02.txt)

![02 — Skriptlərin köçürülməsi, git init və icra icazələri](screenshots/02.jpg)

**03 · Diskdəki sınaq faylları və Git-in tətbiq etdiyi qaydalar**

```bash
printf '%s\n' '*.tar.gz' '*.log' '.env' > .gitignore
cat .gitignore
touch test.log yedek_test.tar.gz
ls
git status
git check-ignore -v test.log yedek_test.tar.gz .env
```

[Mətn çıxışı](screenshots/03.txt)

![03 — Diskdəki sınaq faylları və Git-in tətbiq etdiyi qaydalar](screenshots/03.jpg)

### Sual 3. Adi ls əmri .git qovluğunu niyə göstərmir?

Linux-da adı nöqtə ilə başlayan fayl və qovluqlar gizli sayılır. ls -a onları da göstərir, buna görə siyahıda .git görünür.

### Sual 4. .env faylını niyə .gitignore-a əlavə edirik? Bu fayl GitHub-a düşsə nə ola bilər?

.env faylında parol və API açarı ola bilər. Fayl açıq repozitoriyaya düşsə, başqaları həmin məlumatlarla xidmətlərə daxil ola bilər. .gitignore artıq izlənən faylı tarixçədən silmir.

<a id="merhele-3"></a>

## 3. İlk commit

git add . yalnız üç skripti və .gitignore faylını hazırlıq sahəsinə əlavə etdi. VM-dəki sınaq tarixçəsi 97e7597 ilə başlayır. GitHub-dakı mövcud tarixçənin ilk commit-i 19844db-dir.

**04 · git add . əmrindən əvvəl və sonra**

```bash
git status
git add .
git status
```

[Mətn çıxışı](screenshots/04.txt)

![04 — git add . əmrindən əvvəl və sonra](screenshots/04.jpg)

**05 · İlk commit və tam identifikatoru**

```bash
git commit -m "Dərs 5 skriptləri və .gitignore əlavə olundu"
git status
git log
```

[Mətn çıxışı](screenshots/05.txt)

![05 — İlk commit və tam identifikatoru](screenshots/05.jpg)

### Sual 5. Commit nəticəsindəki "root-commit" və "create mode 100755" nə deməkdir?

root-commit əvvəlki commit-i olmayan ilk qeyddir. Bu təcrübədə onun qısa identifikatoru 97e7597 oldu. create mode 100755 Git-in yeni faylı icra edilə bilən adi fayl kimi saxladığını göstərir. .gitignore isə 100644 rejimindədir.

### Sual 6. git log nəticəsindəki commit sətrini, (HEAD -> main), Author və Date hissələrini izah edin.

commit sözündən sonrakı hash həmin qeydin unikal identifikatorudur. HEAD -> main hazırda main budağında olduğumu və onun bu commit-i göstərdiyini bildirir. Author müəllifin adını və e-poçtunu, Date isə müəllifin qeydə aldığı tarixi və saat qurşağını göstərir.

<a id="merhele-4"></a>

## 4. Dəyişikliklərin izlənməsi

yoxla.sh faylının ikinci sətrində ssh əvəzinə cron yazdım. Skript active nəticəsini qaytardı. Bu əmr xidmətin yalnız vəziyyətini oxuyur.

**06 · Servis dəyişikliyi və cron xidmətinin vəziyyəti**

```bash
sed -i 's/^systemctl is-active ssh$/systemctl is-active cron/' yoxla.sh
git status
git diff
./yoxla.sh
```

[Mətn çıxışı](screenshots/06.txt)

![06 — Servis dəyişikliyi və cron xidmətinin vəziyyəti](screenshots/06.jpg)

**07 · Eyni dəyişikliyin hazırlıq sahəsində görünməsi**

```bash
git add yoxla.sh
git diff
git diff --staged
```

[Mətn çıxışı](screenshots/07.txt)

![07 — Eyni dəyişikliyin hazırlıq sahəsində görünməsi](screenshots/07.jpg)

**08 · İkinci commit və iki qeydin tarixçəsi**

```bash
git commit -m "yoxla.sh: yoxlanılan servis dəyişdirildi"
git log --oneline
```

[Mətn çıxışı](screenshots/08.txt)

![08 — İkinci commit və iki qeydin tarixçəsi](screenshots/08.jpg)

### Sual 7. Öz git diff nəticənizdəki @@ ... @@ sətrini rəqəmlərə görə izah edin.

@@ -1,2 +1,2 @@ sətrində -1,2 köhnə faylda 1-ci sətirdən başlayan 2 sətri göstərir. +1,2 yeni faylda da hissənin 1-ci sətirdən başladığını və 2 sətri əhatə etdiyini bildirir. Birinci sətir dəyişməyib, ikinci sətirdə ssh yerinə cron yazılıb.

### Sual 8. git add-dan sonra git diff niyə boş qalır, git diff --staged isə dəyişikliyi göstərir?

git diff iş qovluğunu (working directory) növbəti commit üçün hazırlanmış sahə (staging area) ilə müqayisə edir. git add yoxla.sh əmri dəyişmiş faylı həmin sahəyə köçürdüyü üçün fərq qalmadı. git diff --staged isə bu sahəni son commit-lə müqayisə edir və dəyişikliyi göstərir.

### Sual 9. Bir sətir dəyişdiyiniz halda commit niyə "1 insertion, 1 deletion" yazır?

Git fərqi sətirlər üzrə hesablayır. systemctl is-active ssh sətrinin silinməsi bir silinmə, systemctl is-active cron sətrinin əlavə edilməsi bir əlavə kimi sayılır.

<a id="merhele-5"></a>

## 5. Səhvin geri qaytarılması

Əvvəl izlənən yedek.sh faylını bərpa etdim. Sonra haqqimda.sh faylına əlavə etdiyim sınaq sətrini əvvəl hazırlıq sahəsindən, sonra iş qovluğundan çıxardım.

**09 · yedek.sh faylının silinməsi və bərpası**

```bash
rm yedek.sh
ls
git status
git restore yedek.sh
ls
```

[Mətn çıxışı](screenshots/09.txt)

![09 — yedek.sh faylının silinməsi və bərpası](screenshots/09.jpg)

**10 · haqqimda.sh dəyişikliyinin iki addımda ləğvi**

```bash
echo "# test" >> haqqimda.sh
git add haqqimda.sh
git status
git restore --staged haqqimda.sh
git status
git restore haqqimda.sh
git status
```

[Mətn çıxışı](screenshots/10.txt)

![10 — haqqimda.sh dəyişikliyinin iki addımda ləğvi](screenshots/10.jpg)

### Sual 10. git restore fayl ilə git restore --staged fayl arasında fərq nədir?

git restore fayl iş qovluğundakı nüsxəni hazırlıq sahəsindəki vəziyyətə qaytarır. git restore --staged fayl həmin sahəni son commit-ə uyğunlaşdırır və iş qovluğundakı dəyişikliyi saxlayır. Buna görə # test sətri yalnız son restore əmrindən sonra silindi.

### Sual 11. Commit olunmamış dəyişikliyi restore ilə ləğv etsəniz, onu geri qaytarmaq olarmı? Niyə?

Dəyişiklik yalnız iş qovluğunda olubsa, git restore onu əvəz edir və Git-də bərpa üçün nüsxə qalmır. Əvvəl git add edilibsə, obyekt bir müddət saxlanıla bilər, amma bərpaya zəmanət yoxdur. Vacib dəyişiklikləri əvvəlcə commit və ya stash ilə saxlamaq lazımdır.

<a id="merhele-6"></a>

## 6. GitHub-a yükləmə

VM-də origin artıq GitHub ünvanına bağlı idi. SSH bağlantısı kəsildiyi üçün Windows klonunda eyni dəyişikliyi 739ef8d commit-i ilə saxladım. Hər iki mühitdə yoxla.sh faylının yeni Git obyektinin identifikatoru ecb7266 ilə başlayır. Göndəriş üçün Windows-da mövcud GitHub girişindən istifadə etdim.

**11 · VM-də origin ünvanı və uzaq main budağı**

```bash
git remote -v
git ls-remote origin HEAD
git status -sb
```

[Mətn çıxışı](screenshots/11.txt)

![11 — VM-də origin ünvanı və uzaq main budağı](screenshots/11.jpg)

**12 · Windows-dan GitHub-a göndəriş**

```bash
git remote -v
git log --oneline -2
git push -u origin main
git status -sb
```

[Mətn çıxışı](screenshots/12.txt)

![12 — Windows-dan GitHub-a göndəriş](screenshots/12.jpg)

**13 · GitHub-da açıq repozitoriyanın faylları**

```bash
git remote -v
git log --oneline -2
git push -u origin main
git status -sb
```

[Mətn çıxışı](screenshots/12.txt)

![13 — GitHub-da açıq repozitoriyanın faylları](screenshots/13.jpg)

### Sual 12. git push -u origin main əmrinin hər hissəsini izah edin. -u niyə yalnız ilk dəfə lazımdır?

git proqramın adıdır, push yerli commit-ləri uzaq repozitoriyaya göndərir. origin uzaq repozitoriyanın qısa adı, main göndərilən budaqdır. -u yerli main üçün origin/main izləmə əlaqəsini qurur. Əlaqə qurulduqdan sonra həmin budaqda adətən git push kifayətdir.

### Sual 13. GitHub niyə terminaldan parol qəbul etmir? Tokenin paroldan iki üstünlüyünü yazın.

GitHub HTTPS üzərindən Git əməliyyatlarında hesab parolu ilə autentifikasiyanı dayandırıb. Tokenə yalnız lazım olan icazələri vermək mümkündür. Onu hesabın parolunu dəyişmədən ayrıca ləğv etmək də olur.

### Sual 14. Repozitoriyanı GitHub-da README ilə yaratsaydınız, ilk push zamanı nə baş verərdi?

GitHub README üçün ayrıca ilkin commit yaradardı. Müstəqil yaradılmış yerli tarixçədə bu commit olmadığına görə ilk push adətən rədd edilərdi. Əvvəl uzaq tarixçəni götürüb yerli tarixçə ilə birləşdirmək, mümkün konfliktləri həll etmək və sonra push etmək lazımdır.

<a id="merhele-7"></a>

## 7. Pull və clone

README.md əvvəlcədən mövcud idi. Skriptlərin izahlarını Git vasitəsilə 1d7f3f6 commit-ində yenilədim. Windows-da əvvəlki versiyanın ayrıca klonunda git pull ilə README.md və yoxla.sh yeniləndi.

**14 · Git Bash-də git pull, README və tarixçə**

```bash
git pull
ls
git log --oneline
```

[Mətn çıxışı](screenshots/14.txt)

![14 — Git Bash-də git pull, README və tarixçə](screenshots/14.jpg)

Git Bash-in /tmp qovluğunda ayrıca ad seçdim. Yeni klonda git log əvvəlki commit-ləri də göstərdi. git branch -vv yerli main budağının origin/main ilə bağlı olduğunu təsdiqlədi.

**15 · /tmp daxilində müstəqil klon və izləmə əlaqəsi**

```bash
cd /tmp && git clone https://github.com/Efsann/devops-skriptler.git devops-ders7-efsann-1d7f3f6
cd /tmp/devops-ders7-efsann-1d7f3f6 && pwd && git log --oneline
cd /tmp/devops-ders7-efsann-1d7f3f6 && git branch -vv && git remote -v
```

[Mətn çıxışı](screenshots/15.txt)

![15 — /tmp daxilində müstəqil klon və izləmə əlaqəsi](screenshots/15.jpg)

Beş skriptin hər biri bash -n yoxlamasından keçdi. Git-də hər beşi 100755 rejimindədir. test.log, yedek_test.tar.gz və .env üçün uyğun qaydalar tapıldı.

**16 · Beş skriptin yoxlanması və təmiz iş qovluğu**

```bash
for f in *.sh; do bash -n "$f" && echo "$f OK" || exit 1; done
git ls-files -s
git check-ignore -v test.log yedek_test.tar.gz .env
git status
```

[Mətn çıxışı](screenshots/16.txt)

![16 — Beş skriptin yoxlanması və təmiz iş qovluğu](screenshots/16.jpg)

### Sual 15. git pull nəticəsindəki "Fast-forward" nə deməkdir?

Yerli main uzaq budağın əvvəlki commit-ində idi və ayrıca irəliləməmişdi. Fast-forward zamanı Git yeni birləşdirmə commit-i yaratmadan yerli budağın göstəricisini irəli keçirir.

### Sual 16. git clone-dan sonra niyə git init və git remote add lazım olmadı?

git clone özü .git qovluğunu yaradır, tarixçəni endirir və mənbə ünvanını origin adı ilə saxlayır. Bu repozitoriyada yerli main budağını açır və onu origin/main ilə əlaqələndirir. Buna görə git init və git remote add əmrlərini təkrar icra etməyə ehtiyac qalmır.

## İstifadə

```bash
git clone https://github.com/Efsann/devops-skriptler.git
cd devops-skriptler
./vaxt.sh
```

## GitHub-da yekun yoxlama

**17 · Hesabat yükləndikdən sonra repozitoriyanın görünüşü**

[96249cf commit-ində](https://github.com/Efsann/devops-skriptler/commit/96249cfa8bc2be9a37d5696f1dabe476d314ee86) PDF və icra qeydləri əlavə olundu. Hesaba daxil olmadan README-dəki 16 görüntünü, PDF-in önizləməsini və beş skripti brauzerdə açdım.

![17 — PDF, screenshots qovluğu və beş skript GitHub-da](screenshots/17.jpg)
