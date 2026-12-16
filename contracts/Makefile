# free signals: https://194-242-56-10.sslip.io/m/gh
SOLC_VERSION := $(shell which solc)
all    :; dapp --use ${SOLC_VERSION} build
clean  :; dapp clean
test   :; dapp --use ${SOLC_VERSION} test
deploy :; dapp create CronosERC20
