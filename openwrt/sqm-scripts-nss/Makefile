include $(TOPDIR)/rules.mk
 
PKG_NAME:=sqm-scripts-nss
PKG_VERSION:=20261202.1
PKG_RELEASE:=1
 
include $(INCLUDE_DIR)/package.mk
 
define Package/sqm-scripts-nss
  TITLE:=SQM scripts for NSS enabled builds
  DEPENDS:=+sqm-scripts +jsonfilter
  PKGARCH:=all
  SECTION:=base
endef
 
define Package/sqm-scripts-nss/description
  Smart Queue Management Scripts for OpenWRT for use with NSS enabled builds.
endef
 
define Build/Configure
endef

define Build/Compile
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) $(CURDIR)/../../files/ $(PKG_BUILD_DIR)
endef

define Package/sqm-scripts-nss/install
	$(INSTALL_DIR) $(1)/usr/lib/sqm
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/files/usr/lib/sqm/nss-rk.qos \
		$(PKG_BUILD_DIR)/files/usr/lib/sqm/nss-rk.qos.help \
		$(1)/usr/lib/sqm/

	$(INSTALL_DIR) $(1)/etc/hotplug.d/iface
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/files/etc/hotplug.d/iface/12-sqm-nss \
		$(1)/etc/hotplug.d/iface/
endef
 
$(eval $(call BuildPackage,sqm-scripts-nss))
