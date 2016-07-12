コマンド



[GITインストール]

sudo apt-add-repository ppa:git-core/ppa

sudo apt-get update

sudo apt-get install git

git config --global user.name "android"

git config --global user.email "android"

git version

[パッケージインストール]

sudo apt-add-repository ppa:openjdk-r/ppa

sudo apt-get update && sudo apt-get install git-core gnupg flex bison gperf libsdl1.2-dev libesd0-dev libwxgtk2.8-dev squashfs-tools build-essential zip curl libncurses5-dev zlib1g-dev openjdk-7-jre openjdk-7-jdk pngcrush schedtool libxml2 libxml2-utils xsltproc lzop libc6-dev schedtool g++-multilib lib32z1-dev lib32ncurses5-dev lib32readline-gplv2-dev gcc-multilib liblz4-1 liblz4-tool texinfo gcc gperf patch automake g++ gawk libexpat1-dev bc autoconf pkg-config liblzma-dev liblzma5 maven

sudo apt-get install openjdk-8-jdk

「JAVA確認]

java -version

javac -version

sudo update-alternatives --config java

sudo update-alternatives --config javac

[repo セットアップ]

mkdir ~/bin

export PATH=~/bin:$PATH

curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo

chmod a+x ~/bin/repo

[ソースコードダウンロード]

mkdir rr

cd rr

repo init -u https://github.com/ResurrectionRemix/platform_manifest.git -b marshmallow

repo sync -j8 -f --force-sync --no-clone-bundle

[ローカルマニフェスト]

mkdir .repo/local_manifests

touch .repo/local_manifests/local_manifests.xml

gedit .repo/local_manifests/local_manifests.xml

[ビルド]

make clean

repo sync -j8 --force-sync

. build/envsetup.sh

brunch kltedcm 2>&1 | tee rr_$(date '+%Y%m%d_%H-%M-%S').log

 ./build.sh kltedcm 2>&1 | tee rr_$(date '+%Y%m%d_%H-%M-%S').log

 ./build_twrp.sh kltedcm 2>&1 | tee rr_$(date '+%Y%m%d_%H-%M-%S').log

[Setting Up CCache]

echo "export USE_CCACHE=1" >> ~/.bashrc

prebuilts/misc/linux-x86/ccache/ccache -M 50G

[device]

BoardConfig.mk

RECOVERY_VARIANT := twrp
