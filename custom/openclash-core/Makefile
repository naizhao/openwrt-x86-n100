include $(TOPDIR)/rules.mk

PKG_NAME:=openclash-core
PKG_VERSION:=1.19.27
PKG_RELEASE:=1

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
	CATEGORY:=LuCI
	SUBMENU:=3. Applications
	TITLE:=OpenClash Core Files (mihomo + GeoIP/GeoSite)
	PKGARCH:=x86_64
	DEPENDS:=+luci-app-openclash
endef

define Package/$(PKG_NAME)/description
	Pre-downloaded OpenClash core files for x86_64 (Intel N100 / KVM).
	Includes mihomo (clash meta) core, GeoIP.dat, and GeoSite.dat.
endef

MIHOMO_VERSION:=$(PKG_VERSION)

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)

	# Modern OpenClash uses a single mihomo (clash.meta) core.
	# 基线 amd64-v1: GOAMD64=v1, 任何 x86_64 都能跑(含 KVM 默认 CPU 模型);
	# N100 原生支持 v3, 但虚拟机里 CPU 特性可能不透传, 故取最稳的 v1。
	curl -sL -m 120 --retry 3 https://github.com/MetaCubeX/mihomo/releases/download/v$(MIHOMO_VERSION)/mihomo-linux-amd64-v$(MIHOMO_VERSION).gz -o $(PKG_BUILD_DIR)/mihomo.gz
	gzip -d $(PKG_BUILD_DIR)/mihomo.gz
	mv $(PKG_BUILD_DIR)/mihomo $(PKG_BUILD_DIR)/clash_meta

	# GeoIP / GeoSite databases (Loyalsoldier v2ray-rules-dat)
	curl -sL -m 120 --retry 3 https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geoip.dat -o $(PKG_BUILD_DIR)/GeoIP.dat
	curl -sL -m 120 --retry 3 https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geosite.dat -o $(PKG_BUILD_DIR)/GeoSite.dat
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/etc/openclash/core
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/clash_meta $(1)/etc/openclash/core/clash_meta

	$(INSTALL_DIR) $(1)/etc/openclash
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/GeoIP.dat $(1)/etc/openclash/GeoIP.dat
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/GeoSite.dat $(1)/etc/openclash/GeoSite.dat
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
