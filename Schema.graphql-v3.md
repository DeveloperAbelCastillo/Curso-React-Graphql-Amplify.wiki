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
	precioBase: String!
}

type CaracteristicasProducto @model (timestamps:{createdAt: "creado", updatedAt: "modificado"})
	@key(name:"porProducto" fields:["productoID"])
	@key(name:"porCaracteristica" fields:["caracteristicaID"]){
	id: ID!
	caracteristicaID: ID!
	productoID: ID!
	caracteristica: Caracteristica! @connection(fields: ["caracteristicaID"])
	producto: Producto! @connection(fields: ["productoID"])
	precioAdicional: String!
}

--Clientes
type Cliente @model (timestamps:{createdAt: "creado", updatedAt: "modificado"})
	@key(name:"porEmail" fields:["email"])
	@key(name:"porTelefono" fields:["telefono"]){
	id: ID!
	nombre: String!
	apellidos: String!
	email: String!
	telefono: String!
	compras: [Compra] @connection(keyName="porCliente" fields:"id")
}

type Compra @model (timestamps:{createdAt: "creado", updatedAt: "modificado"})
	@key(name:"porCliente" fields:"clienteID"){
	id: ID!
	costoTotal: String!
	productos: [Producto] @connection(keyName="porCompra" fields:["id"])
	clienteID: ID!
	cliente: Cliente! @connection(fields:["clienteID"])
	estrellas: String!
	estrellasCanjeadas: Int!
	vencimiento: AWSDate
}

type ProductosCompra @model (timestamps:{createdAt: "creado", updatedAt: "modificado"})
	@key(name:"porCompra" fields:["compraID"]){
	id: ID!
	compraID: ID!
	compra: Compra! @connection(fields: ["compraID"])
	productoID: ID!
	producto: Producto! @connection(fields: ["productoID"])
	costo: String!
}

--Fidelidad
type EstrellasCanje @model (timestamps:{createdAt: "creado", updatedAt: "modificado"})
	@key(name:"porCliente" fields:["clienteID"]){
	id: ID!
	clienteID: ID!
	cliente: Cliente! @connection(fields:["clienteID"])
	productoID: ID!
	producto: Producto! @connection(fields: ["productoID"])
	estrellas: Int!	
}

--Configuracion
type Parametros @model (timestamps:{createdAt: "creado", updatedAt: "modificado"})
	id: ID!
	llave: String!
	valor: String!
	modificable: Boolean!
}
--Agregar parametro para valor de 1 estrella
--Agregar parametro para la vigencia de cada estrella