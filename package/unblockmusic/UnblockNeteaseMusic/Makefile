include $(TOPDIR)/rules.mk

PKG_NAME:=UnblockNeteaseMusic
PKG_VERSION:=0.29.0
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/UnblockNeteaseMusic/server/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=8a4c3fc7c62627d66f65710157921e06ccd6ba663a8da45dda046f6eeed94c3f

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/UnblockNeteaseMusic
  SECTION:=multimedia
  CATEGORY:=Multimedia
  TITLE:=Revive Netease Cloud Music (NodeJS)
  URL:=https://github.com/UnblockNeteaseMusic/server
  DEPENDS:=+node
  PKGARCH:=all
endef

define Package/UnblockNeteaseMusic/description
 Revive Netease Cloud Music (NodeJS server core)
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)/dist
	$(TAR) -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)/dist --strip-components=1
	echo "$(PKG_VERSION)" > $(PKG_BUILD_DIR)/dist/core_ver
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/UnblockNeteaseMusic/install
	$(INSTALL_DIR) $(1)/usr/share/$(PKG_NAME)
	$(CP) $(PKG_BUILD_DIR)/dist/* $(1)/usr/share/$(PKG_NAME)
endef

$(eval $(call BuildPackage,UnblockNeteaseMusic))
