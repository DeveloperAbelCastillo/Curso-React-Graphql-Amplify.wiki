--Productos
type Categoria @model (timestamps:{createdAt: "creado", updatedAt: "modificado"})
	@key(name:"hijos" fields:["categoriaPadreID"])
	@key(name:"padre" fields:["id"]){
	id: ID!
	titulo: String!
	categoriaPadreID: ID
	subCategorias: [Categoria] @connection(keyName: "hijos", fields: ["id"])
	categoriaPadre: Categoria @connection(keyName:"padre", fields:["categoriaPadreID"])
}

type Caracteristica @model (timestamps:{createdAt: "creado", updatedAt: "modificado"})
	@key(name:"hijos" fields:["caracteristicaPadreID"])
	@key(name:"padre" fields:["id"]){
	id: ID!
	titulo: String!
	descripcion: String
	caracteristicaPadreID: ID
	subCaracteristicas: [Caracteristica] @connection(keyName:"hijos", fields:["id"]
	caracteristicaPadre: Caracteristica @connection(keyName:"padre", fields:["caracteristicaPadreID"])
	productos: [CaracteristicasProducto] @connection(keyName:"porCaracteristica", fields: ["id"])
}

type Producto @model (timestamps:{createdAt: "creado", updatedAt: "modificado"}){
	id: ID!
	titulo: String!
	descripcion: String!
	categoria: Categoria! @connection
	caracteristicas: [CaracteristicasProducto] @connection(keyName:"porProducto", fields:["id"])
}

type CaracteristicasProducto @model (timestamps:{createdAt: "creado", updatedAt: "modificado"})
	@key(name:"porProducto" fields:["productoID"])
	@key(name:"porCaracteristica" fields:["caracteristicaID"]){
	id: ID!
	caracteristicaID: ID!
	productoID: ID!
	caracteristica: Caracteristica! @connection(fields: ["caracteristicaID"])
	producto: Producto! @connection(fields: ["productoID"])
}