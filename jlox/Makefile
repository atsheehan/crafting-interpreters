SRC := $(shell find src/main/java -name '*.java')
LOX_DIR := src/main/java/com/craftinginterpreters/lox

build: $(SRC)
	javac -d build $(SRC)

generate:
	javac -d build src/main/java/com/craftinginterpreters/tool/GenerateAst.java
	java -cp build com.craftinginterpreters.tool.GenerateAst $(LOX_DIR)

run: build
	java -cp build com.craftinginterpreters.lox.Lox $(ARGS)

clean:
	rm -rf build
