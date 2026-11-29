include $(TOPDIR)/rules.mk

PKG_NAME:=ipq-wifi-jdcloud_ax1800-pro
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

define Package/ipq-wifi-jdcloud_ax1800-pro
  SUBMENU:=ath10k Board-Specific Overrides
  SECTION:=firmware
  CATEGORY:=Firmware
  DEPENDS:=@TARGET_qualcommax
  TITLE:=board-2.bin Overrides for JDCloud AX1800 Pro
  PKGARCH:=all
endef

define Package/ipq-wifi-jdcloud_ax1800-pro/description
Board-specific calibration data for JDCloud AX1800 Pro (IPQ6018).
endef

define Build/Compile
endef

define Package/ipq-wifi-jdcloud_ax1800-pro/install
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/IPQ6018/hw1.0
	$(INSTALL_DATA) ./src/board-jdcloud_ax1800-pro.ipq6018 $(1)/lib/firmware/ath11k/IPQ6018/hw1.0/board-2.bin
endef

$(eval $(call BuildPackage,ipq-wifi-jdcloud_ax1800-pro))
