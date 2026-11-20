include $(TOPDIR)/rules.mk

PKG_NAME    := extender
PKG_VERSION := 1.0.0
PKG_RELEASE := 1

include $(INCLUDE_DIR)/package.mk

define Package/extender
  SECTION  := utils
  CATEGORY := Utilities
  TITLE    := Extender mode support scripts
endef

define Package/extender/description
  Provides the init script and UCI configuration required to
  enable and manage Extender mode.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
	# Shell-only package — nothing to compile
endef

define Package/extender/conffiles
/etc/config/extender
endef

define Package/extender/install
	$(INSTALL_DIR)  $(1)/etc/init.d
	$(INSTALL_BIN)  ./files/etc/init.d/extender  $(1)/etc/init.d/
	$(INSTALL_DIR)  $(1)/etc/config
	$(INSTALL_CONF) ./files/etc/config/extender  $(1)/etc/config/
endef


$(eval $(call BuildPackage,extender))
