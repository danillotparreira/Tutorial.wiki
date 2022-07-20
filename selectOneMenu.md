
```java
package br.com.tutorial.model.enums;

public enum Sexo{
    MASCULINO("Masculino"),
    FEMININO("Feminino");

    private String texto;

    private Sexo(String texto) {
        this.texto = texto;
    }
    public String getTexto() {
        return texto;
    }
}
```
```xhtml
<p:importEnum type="br.com.tutorial.model.enums.Sexo" var="ENUM" allSuffix="ALL_ENUM_VALUES"/>
<p:selectOneMenu id="sexo" value="#{pessoaController.selected.sexo}">
    <f:selectItems value="#{ENUM.ALL_ENUM_VALUES}" var="item" itemValue="#{item.toString()}" itemLabel="#{item.text}"/>
</p:selectOneMenu>
```