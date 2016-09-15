h2. Overview

In the past, Groovy showed a lot of bridge methods and useless stack frames.
The filter below was used to dealing with them.
Currently we don't see these with Groovy 2.4.7, so I removed the code as untestable/not useful in the future.

h2. Code

h3.  Exceptions::setupTransformOnRethrowDefaultConfig()
```java
.replaceStackTrace(ExceptionTransformerBuilder.FILTER_GROOVY_SYNTHETIC)
```


h3. ExceptionTransformerBuilder

```java
    public static final Function<StackTraceElement[],StackTraceElement[]> FILTER_GROOVY_SYNTHETIC = ExceptionTransformerBuilder::filterGroovySyntheticFrames;

    /**
     * Removes a some extraneous Groovy frames, related to the MOP and closure calling convention.
     * If you use Groovy, you would want to enable this.
     *
     * @param stack the raw stack frames
     * @return the transformed stack frames
     */
    @Contract("_->_")
    private static @NotNull StackTraceElement[] filterGroovySyntheticFrames(StackTraceElement[] stack) {
        for (int i = 0; i < stack.length; i++) {
            StackTraceElement frame = stack[i];
            if (frame==null) continue;

            if (frame.getLineNumber() < 0) {
                boolean sameAsPrev = i != 0 && stack[i - 1] != null &&
                        Objects.equals(stack[i - 1].getClassName(), frame.getClassName()) &&
                        Objects.equals(stack[i - 1].getMethodName(), frame.getMethodName());
                boolean sameAsNext = i < stack.length - 1 && stack[i + 1] != null &&
                        Objects.equals(stack[i + 1].getClassName(), frame.getClassName()) &&
                        Objects.equals(stack[i + 1].getMethodName(), frame.getMethodName());
                if (sameAsPrev || sameAsNext) {
                    stack[i] = null;
                }
            }

            boolean syntheticTrampoline = "callCurrent".equals(frame.getMethodName())
                    && frame.getClassName().contains("$")
                    && frame.getFileName() == null;

            if (syntheticTrampoline) {
                stack[i] = null;
            }
        }

        return stack;
    }
```


h3. ExceptionsTransformationsSpec

```groovy
    def "the "() {
        setup:
        def transformer = new ExceptionTransformerBuilder()
                // suppress frameworks
                .filterStackFramesForClass(~/org\.spockframework\.(runtime|util)\..*/)
                .filterStackFramesForClassPrefix('org.junit.')
                .filterStackFramesForClassPrefix('com.intellij.')
                .build()

        def transformerGroovy = new ExceptionTransformerBuilder()
                .filterStackFramesForClass(~/org\.spockframework\.(runtime|util)\..*/)
                .filterStackFramesForClassPrefix('org.junit.')
                .filterStackFramesForClassPrefix('com.intellij.')
                .replaceStackTrace(ExceptionTransformerBuilder.FILTER_GROOVY_SYNTHETIC)
                .build()

        when:
        def groovyException = { -> return { it -> new Exception() }(null)}()
        def transformed = transformer.apply(groovyException)
        def transformedGroovy = transformer.apply(groovyException)

        then:
        transformedGroovy==transformed
        Exceptions.toString(transformedGroovy).replace(System.lineSeparator(), '\n') ==
                ''''''.replaceAll(STACKTRACE_LITERAL_PRETTYPRINT, '')
        Exceptions.toString(transformed).replace(System.lineSeparator(), '\n') ==
                ''''''.replaceAll(STACKTRACE_LITERAL_PRETTYPRINT, '')
    }
```