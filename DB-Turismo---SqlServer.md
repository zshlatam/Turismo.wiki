
USE [master]
GO
/****** Object:  Database [Turismo]    Script Date: 31-10-2022 10:22:49 ******/
CREATE DATABASE [Turismo]
 CONTAINMENT = NONE
 ON  PRIMARY 
( NAME = N'Turismo', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\Turismo.mdf' , SIZE = 8192KB , MAXSIZE = UNLIMITED, FILEGROWTH = 65536KB )
 LOG ON 
( NAME = N'Turismo_log', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\Turismo_log.ldf' , SIZE = 8192KB , MAXSIZE = 2048GB , FILEGROWTH = 65536KB )
 WITH CATALOG_COLLATION = DATABASE_DEFAULT
GO
ALTER DATABASE [Turismo] SET COMPATIBILITY_LEVEL = 150
GO
IF (1 = FULLTEXTSERVICEPROPERTY('IsFullTextInstalled'))
begin
EXEC [Turismo].[dbo].[sp_fulltext_database] @action = 'enable'
end
GO
ALTER DATABASE [Turismo] SET ANSI_NULL_DEFAULT OFF 
GO
ALTER DATABASE [Turismo] SET ANSI_NULLS OFF 
GO
ALTER DATABASE [Turismo] SET ANSI_PADDING OFF 
GO
ALTER DATABASE [Turismo] SET ANSI_WARNINGS OFF 
GO
ALTER DATABASE [Turismo] SET ARITHABORT OFF 
GO
ALTER DATABASE [Turismo] SET AUTO_CLOSE OFF 
GO
ALTER DATABASE [Turismo] SET AUTO_SHRINK OFF 
GO
ALTER DATABASE [Turismo] SET AUTO_UPDATE_STATISTICS ON 
GO
ALTER DATABASE [Turismo] SET CURSOR_CLOSE_ON_COMMIT OFF 
GO
ALTER DATABASE [Turismo] SET CURSOR_DEFAULT  GLOBAL 
GO
ALTER DATABASE [Turismo] SET CONCAT_NULL_YIELDS_NULL OFF 
GO
ALTER DATABASE [Turismo] SET NUMERIC_ROUNDABORT OFF 
GO
ALTER DATABASE [Turismo] SET QUOTED_IDENTIFIER OFF 
GO
ALTER DATABASE [Turismo] SET RECURSIVE_TRIGGERS OFF 
GO
ALTER DATABASE [Turismo] SET  DISABLE_BROKER 
GO
ALTER DATABASE [Turismo] SET AUTO_UPDATE_STATISTICS_ASYNC OFF 
GO
ALTER DATABASE [Turismo] SET DATE_CORRELATION_OPTIMIZATION OFF 
GO
ALTER DATABASE [Turismo] SET TRUSTWORTHY OFF 
GO
ALTER DATABASE [Turismo] SET ALLOW_SNAPSHOT_ISOLATION OFF 
GO
ALTER DATABASE [Turismo] SET PARAMETERIZATION SIMPLE 
GO
ALTER DATABASE [Turismo] SET READ_COMMITTED_SNAPSHOT OFF 
GO
ALTER DATABASE [Turismo] SET HONOR_BROKER_PRIORITY OFF 
GO
ALTER DATABASE [Turismo] SET RECOVERY FULL 
GO
ALTER DATABASE [Turismo] SET  MULTI_USER 
GO
ALTER DATABASE [Turismo] SET PAGE_VERIFY CHECKSUM  
GO
ALTER DATABASE [Turismo] SET DB_CHAINING OFF 
GO
ALTER DATABASE [Turismo] SET FILESTREAM( NON_TRANSACTED_ACCESS = OFF ) 
GO
ALTER DATABASE [Turismo] SET TARGET_RECOVERY_TIME = 60 SECONDS 
GO
ALTER DATABASE [Turismo] SET DELAYED_DURABILITY = DISABLED 
GO
ALTER DATABASE [Turismo] SET ACCELERATED_DATABASE_RECOVERY = OFF  
GO
EXEC sys.sp_db_vardecimal_storage_format N'Turismo', N'ON'
GO
ALTER DATABASE [Turismo] SET QUERY_STORE = OFF
GO
USE [Turismo]
GO
/****** Object:  Table [dbo].[Acompanante]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Acompanante](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Rut] [nvarchar](10) NOT NULL,
	[Nombre] [nvarchar](50) NOT NULL,
	[Apaterno] [nvarchar](50) NOT NULL,
	[Amaterno] [nvarchar](50) NOT NULL,
	[ReservaId] [int] NOT NULL,
 CONSTRAINT [PK_Acompanante] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[CheckIn]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[CheckIn](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [nvarchar](200) NULL,
	[Fecha] [date] NOT NULL,
	[ReservaId] [int] NOT NULL,
 CONSTRAINT [PK_CheckIn] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[CheckOut]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[CheckOut](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [nvarchar](200) NULL,
	[Fecha] [date] NOT NULL,
	[CheckInId] [int] NOT NULL,
 CONSTRAINT [PK_CheckOut] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Ciudad]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Ciudad](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [nvarchar](50) NOT NULL,
 CONSTRAINT [PK_Ciudad] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Departamento]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Departamento](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[NroDepartamento] [int] NOT NULL,
	[NroPiso] [int] NULL,
	[NroHabitaciones] [int] NOT NULL,
	[Descripcion] [nvarchar](max) NOT NULL,
	[Direccion] [nvarchar](200) NOT NULL,
	[Bano] [bit] NOT NULL,
	[Cocina] [bit] NOT NULL,
	[Piscina] [bit] NOT NULL,
	[Patio] [bit] NOT NULL,
	[Estacionamiento] [bit] NOT NULL,
	[Jacuzzi] [bit] NOT NULL,
	[Tv] [bit] NOT NULL,
	[Parrilla] [bit] NOT NULL,
	[Fumadores] [bit] NOT NULL,
	[Wifi] [bit] NOT NULL,
	[Lavadora] [bit] NOT NULL,
	[CamaraSeguridad] [bit] NOT NULL,
	[AireAcondicionado] [bit] NOT NULL,
	[CiudadId] [int] NOT NULL,
	[EstadoDepartamentoId] [int] NOT NULL,
 CONSTRAINT [PK_Departamento] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
/****** Object:  Table [dbo].[EstadoDepartamento]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[EstadoDepartamento](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [nvarchar](50) NOT NULL,
 CONSTRAINT [PK_EstadoDepartamento] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[EstadoReserva]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[EstadoReserva](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [nvarchar](50) NOT NULL,
 CONSTRAINT [PK_EstadoReserva] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[ImagenDepartamento]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[ImagenDepartamento](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[RutaImagen1] [nvarchar](max) NULL,
	[RutaImagen2] [nvarchar](max) NULL,
	[RutaImagen3] [nvarchar](max) NULL,
	[RutaImagen4] [nvarchar](max) NULL,
	[RutaImagen5] [nvarchar](max) NULL,
	[DepartamentoId] [int] NOT NULL,
 CONSTRAINT [PK_ImagenDepartamento] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Mantenimiento]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Mantenimiento](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [nvarchar](max) NOT NULL,
	[Fecha] [date] NOT NULL,
	[DepartamentoId] [int] NOT NULL,
 CONSTRAINT [PK_Mantenimiento] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Pago]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Pago](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Detalle] [nvarchar](200) NULL,
	[ReservaId] [int] NOT NULL,
 CONSTRAINT [PK_Pago] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Reserva]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Reserva](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[FechaReserva] [date] NOT NULL,
	[FechaTerminoReserva] [date] NOT NULL,
	[FechaPedidoReserva] [date] NOT NULL,
	[DepartamentoId] [int] NOT NULL,
	[EstadoReservaId] [int] NOT NULL,
	[UsuarioId] [int] NOT NULL,
 CONSTRAINT [PK_Reserva] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[ReservaServicioExtra]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[ReservaServicioExtra](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [nvarchar](max) NULL,
	[ReservaId] [int] NOT NULL,
	[ServicioExtraId] [int] NOT NULL,
 CONSTRAINT [PK_ReservaServicioExtra] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
/****** Object:  Table [dbo].[ServicioExtra]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[ServicioExtra](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [varchar](200) NOT NULL,
 CONSTRAINT [PK_ServicioExtra] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[ServiciosDepartamento]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[ServiciosDepartamento](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Bano] [int] NOT NULL,
	[Cocina] [int] NOT NULL,
	[Piscina] [int] NOT NULL,
	[PatioTrasero] [int] NOT NULL,
	[Estacionamiento] [int] NOT NULL,
	[Jacuzzi] [int] NOT NULL,
	[Tv] [int] NOT NULL,
	[Parilla] [int] NOT NULL,
	[Fumadores] [int] NOT NULL,
	[Wifi] [int] NOT NULL,
	[Lavadora] [int] NOT NULL,
	[CamaraSeguridad] [int] NOT NULL,
	[AireAcondicionado] [int] NOT NULL,
 CONSTRAINT [PK_ServiciosDepartamento] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[TipoPago]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[TipoPago](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [nvarchar](50) NOT NULL,
 CONSTRAINT [PK_TipoPago] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[TiposOperaciones]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[TiposOperaciones](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [nvarchar](50) NOT NULL,
 CONSTRAINT [PK_TiposOperaciones] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[TipoUsuario]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[TipoUsuario](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [nvarchar](50) NOT NULL,
 CONSTRAINT [PK_TipoUsuario] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Transacciones]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Transacciones](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[UsuarioId] [nvarchar](100) NOT NULL,
	[FechaTransaccion] [datetime] NOT NULL,
	[Monto] [decimal](18, 2) NOT NULL,
	[TipoOperacionId] [int] NOT NULL,
	[Nota] [nvarchar](1000) NULL,
 CONSTRAINT [PK_Transacciones] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Usuario]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Usuario](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Email] [nvarchar](50) NOT NULL,
	[EmailNormalizado] [nvarchar](50) NULL,
	[PasswordHash] [nvarchar](max) NOT NULL,
 CONSTRAINT [PK_Usuario] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
ALTER TABLE [dbo].[Acompanante]  WITH CHECK ADD  CONSTRAINT [FK_Acompanante_Reserva] FOREIGN KEY([ReservaId])
REFERENCES [dbo].[Reserva] ([Id])
GO
ALTER TABLE [dbo].[Acompanante] CHECK CONSTRAINT [FK_Acompanante_Reserva]
GO
ALTER TABLE [dbo].[CheckIn]  WITH CHECK ADD  CONSTRAINT [FK_CheckIn_Reserva] FOREIGN KEY([ReservaId])
REFERENCES [dbo].[Reserva] ([Id])
GO
ALTER TABLE [dbo].[CheckIn] CHECK CONSTRAINT [FK_CheckIn_Reserva]
GO
ALTER TABLE [dbo].[CheckOut]  WITH CHECK ADD  CONSTRAINT [FK_CheckOut_CheckIn] FOREIGN KEY([CheckInId])
REFERENCES [dbo].[CheckIn] ([Id])
GO
ALTER TABLE [dbo].[CheckOut] CHECK CONSTRAINT [FK_CheckOut_CheckIn]
GO
ALTER TABLE [dbo].[Departamento]  WITH CHECK ADD  CONSTRAINT [FK_Departamento_Ciudad] FOREIGN KEY([CiudadId])
REFERENCES [dbo].[Ciudad] ([Id])
GO
ALTER TABLE [dbo].[Departamento] CHECK CONSTRAINT [FK_Departamento_Ciudad]
GO
ALTER TABLE [dbo].[Departamento]  WITH CHECK ADD  CONSTRAINT [FK_Departamento_EstadoDepartamento] FOREIGN KEY([EstadoDepartamentoId])
REFERENCES [dbo].[EstadoDepartamento] ([Id])
GO
ALTER TABLE [dbo].[Departamento] CHECK CONSTRAINT [FK_Departamento_EstadoDepartamento]
GO
ALTER TABLE [dbo].[ImagenDepartamento]  WITH CHECK ADD  CONSTRAINT [FK_ImagenDepartamento_Departamento] FOREIGN KEY([DepartamentoId])
REFERENCES [dbo].[Departamento] ([Id])
GO
ALTER TABLE [dbo].[ImagenDepartamento] CHECK CONSTRAINT [FK_ImagenDepartamento_Departamento]
GO
ALTER TABLE [dbo].[Mantenimiento]  WITH CHECK ADD  CONSTRAINT [FK_Mantenimiento_Departamento] FOREIGN KEY([DepartamentoId])
REFERENCES [dbo].[Departamento] ([Id])
GO
ALTER TABLE [dbo].[Mantenimiento] CHECK CONSTRAINT [FK_Mantenimiento_Departamento]
GO
ALTER TABLE [dbo].[Pago]  WITH CHECK ADD  CONSTRAINT [FK_Pago_Reserva] FOREIGN KEY([ReservaId])
REFERENCES [dbo].[Reserva] ([Id])
GO
ALTER TABLE [dbo].[Pago] CHECK CONSTRAINT [FK_Pago_Reserva]
GO
ALTER TABLE [dbo].[Reserva]  WITH CHECK ADD  CONSTRAINT [FK_Reserva_Departamento] FOREIGN KEY([DepartamentoId])
REFERENCES [dbo].[Departamento] ([Id])
GO
ALTER TABLE [dbo].[Reserva] CHECK CONSTRAINT [FK_Reserva_Departamento]
GO
ALTER TABLE [dbo].[Reserva]  WITH CHECK ADD  CONSTRAINT [FK_Reserva_EstadoReserva] FOREIGN KEY([EstadoReservaId])
REFERENCES [dbo].[EstadoReserva] ([Id])
GO
ALTER TABLE [dbo].[Reserva] CHECK CONSTRAINT [FK_Reserva_EstadoReserva]
GO
ALTER TABLE [dbo].[Reserva]  WITH CHECK ADD  CONSTRAINT [FK_Reserva_Usuario] FOREIGN KEY([UsuarioId])
REFERENCES [dbo].[Usuario] ([Id])
GO
ALTER TABLE [dbo].[Reserva] CHECK CONSTRAINT [FK_Reserva_Usuario]
GO
ALTER TABLE [dbo].[ReservaServicioExtra]  WITH CHECK ADD  CONSTRAINT [FK_ReservaServicioExtra_Reserva] FOREIGN KEY([ReservaId])
REFERENCES [dbo].[Reserva] ([Id])
GO
ALTER TABLE [dbo].[ReservaServicioExtra] CHECK CONSTRAINT [FK_ReservaServicioExtra_Reserva]
GO
ALTER TABLE [dbo].[ReservaServicioExtra]  WITH CHECK ADD  CONSTRAINT [FK_ReservaServicioExtra_ServicioExtra] FOREIGN KEY([ServicioExtraId])
REFERENCES [dbo].[ServicioExtra] ([Id])
GO
ALTER TABLE [dbo].[ReservaServicioExtra] CHECK CONSTRAINT [FK_ReservaServicioExtra_ServicioExtra]
GO
ALTER TABLE [dbo].[Transacciones]  WITH CHECK ADD  CONSTRAINT [FK_Transacciones_TiposOperaciones] FOREIGN KEY([TipoOperacionId])
REFERENCES [dbo].[TiposOperaciones] ([Id])
GO
ALTER TABLE [dbo].[Transacciones] CHECK CONSTRAINT [FK_Transacciones_TiposOperaciones]
GO
/****** Object:  StoredProcedure [dbo].[SP_INSERTAR_MANTENIMIENTO]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

create     PROCEDURE [dbo].[SP_INSERTAR_MANTENIMIENTO] 
	@Descripcion nvarchar(max),
	@Fecha date,
	@DepartamentoId int

AS
BEGIN

	SET NOCOUNT ON;

	INSERT INTO Mantenimiento(Descripcion,Fecha,DepartamentoId)
	Values(@Descripcion,@Fecha,@DepartamentoId);

	SELECT SCOPE_IDENTITY();
END
GO
/****** Object:  StoredProcedure [dbo].[SP_INSERTAR_RESERVA]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

CREATE   PROCEDURE [dbo].[SP_INSERTAR_RESERVA] 
	@FechaReserva date,
	@FechaTerminoReserva date,
	@FechaPedidoReserva date,
	@DepartamentoId int,
	@EstadoReservaId int,
	@UsuarioId int
AS
BEGIN

	SET NOCOUNT ON;

	INSERT INTO Reserva(FechaReserva,FechaTerminoReserva,FechaPedidoReserva,DepartamentoId,EstadoReservaId,UsuarioId)
	Values(@FechaReserva,@FechaTerminoReserva,@FechaPedidoReserva,
	@DepartamentoId,@EstadoReservaId,@UsuarioId);

	SELECT SCOPE_IDENTITY();
END
GO
/****** Object:  StoredProcedure [dbo].[SP_SELECCIONAR_TRANSACCIONES]    Script Date: 31-10-2022 10:22:50 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
-- =============================================
-- Author:		<Author,,Name>
-- Create date: <Create Date,,>
-- Description:	<Description,,>
-- =============================================
CREATE PROCEDURE [dbo].[SP_SELECCIONAR_TRANSACCIONES] 
	@fecha DATE
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

	SELECT Transacciones.Id, UsuarioId, Monto, Nota, descripcion
	FROM Transacciones
	INNER JOIN TiposOperaciones 
	ON Transacciones.TipoOperacionId = TiposOperaciones.Id
	WHERE FechaTransaccion = @fecha
	ORDER BY UsuarioId DESC
END
GO
USE [master]
GO
ALTER DATABASE [Turismo] SET  READ_WRITE 
GO
