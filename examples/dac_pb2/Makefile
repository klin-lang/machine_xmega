KLIN ?= klin

.PHONY: all emit clean

all: emit

emit: out/dac.c

out/dac.c out/dac.link: dac.kl $(wildcard ../../machine_xmega/*.kl)
	@mkdir -p out
	@case "$(KLIN)" in \
	  *.dart) dart run "$(KLIN)" --emit-c dac.kl ;; \
	  *) "$(KLIN)" --emit-c dac.kl ;; \
	esac

clean:
	rm -rf out
