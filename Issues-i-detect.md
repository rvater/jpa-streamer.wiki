** during FieldGeneratorProcessor
```
Caused by: java.lang.StringIndexOutOfBoundsException: begin 0, end -1, length 104
    at java.lang.String.checkBoundsBeginEnd (String.java:3319)
    at java.lang.String.substring (String.java:1874)
    at com.speedment.jpastreamer.fieldgenerator.internal.typeparser.TypeParser.parseNode (TypeParser.java:56)
    at com.speedment.jpastreamer.fieldgenerator.internal.typeparser.TypeParser.render (TypeParser.java:36)
    at com.speedment.jpastreamer.fieldgenerator.internal.InternalFieldGeneratorProcessor.fieldType (InternalFieldGeneratorProcessor.java:321)
    at com.speedment.jpastreamer.fieldgenerator.internal.InternalFieldGeneratorProcessor.referenceType (InternalFieldGeneratorProcessor.java:281)
    at com.speedment.jpastreamer.fieldgenerator.internal.InternalFieldGeneratorProcessor.addFieldToClass (InternalFieldGeneratorProcessor.java:240)
    at com.speedment.jpastreamer.fieldgenerator.internal.InternalFieldGeneratorProcessor.lambda$generatedEntity$10 (InternalFieldGeneratorProcessor.java:223)
    at java.util.HashMap.forEach (HashMap.java:1336)
    at com.speedment.jpastreamer.fieldgenerator.internal.InternalFieldGeneratorProcessor.generatedEntity (InternalFieldGeneratorProcessor.java:222)
    at com.speedment.jpastreamer.fieldgenerator.internal.InternalFieldGeneratorProcessor.generateFields (InternalFieldGeneratorProcessor.java:165)
    at com.speedment.jpastreamer.fieldgenerator.internal.InternalFieldGeneratorProcessor.lambda$process$1 (InternalFieldGeneratorProcessor.java:103)
    at java.util.stream.ForEachOps$ForEachOp$OfRef.accept (ForEachOps.java:183)
    at java.util.stream.ReferencePipeline$2$1.accept (ReferencePipeline.java:177)
```

Entity-Field Definition is:
```java
    @Column(name = "ISO_A_3", nullable = false)
    @Size(min = 3, max = 3)
    @NotBlank
    private String isoAlpha3;
```

Fix:
Replace InternalFieldGeneratorProcessor#fieldType
```java
    private Type fieldType(Element field) {
        TypeParser typeParser = new TypeParser();
        return typeParser.render(field.asType().toString());
    }
```
with
```java
    private Type fieldType(Element field) {
        TypeParser typeParser = new TypeParser();
        var realType = processingEnvironment.getTypeUtils().asElement(field.asType());
        if( realType != null )
           return typeParser.render(realType.toString());
        else 
           return typeParser.render(field.asType().toString());
    }
```