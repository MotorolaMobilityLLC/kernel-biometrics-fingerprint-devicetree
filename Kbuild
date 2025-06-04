ifeq ($(CONFIG_MMI_DEVICE_DTBS),y)

dtbo-$(CONFIG_VANTG_DTB) += canoe-fingerprint-vantg-evb-overlay.dtbo

else

ifeq ($(CONFIG_ARCH_CANOE), y)
dtbo-y += canoe-fingerprint.dtbo
endif

endif # end of CONFIG_MMI_DEVICE_DTBS

ifeq ($(CONFIG_ARCH_SUN), y)
dtbo-y += sun-fingerprint.dtbo
endif

always-y	:= $(dtb-y) $(dtbo-y)
subdir-y	:= $(dts-dirs)
clean-files	:= *.dtb *.dtbo
