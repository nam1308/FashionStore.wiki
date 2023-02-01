<?php
?>

@section("js_pos")
    <script type="text/babel">


        const ItemMenu = ({item, removeItem, onChangeName}) => {
            useEffect(() => {
            }, []);
            return (

                <li className="dd-item dd3-item"
                    data-id={item.id}
                    data-key={item.key}
                    data-title={item.title}
                    data-slug={item.slug}
                    data-type={item.type}>
                    <div className="dd3-content">
                        <Collapse className={`w-100 collapse-custom`} accordion collapsible="header">
                            <Collapse.Panel showArrow={false}
                                            extra={<Space>
                                                <i className="icon-menu dd-handle"/>
                                                <a onClick={e => removeItem(item, e)} className="btn">
                                                    <i className="icon-trash"/>
                                                </a>
                                            </Space>}
                                            header={item.title}
                                            key={item.id}>
                                <Form.Item
                                    className={`mb-0`}
                                    label="Tên hiển thị">
                                    <Input
                                        onChange={e => onChangeName(item, e.target.value)}
                                        defaultValue={item.title} placeholder="Tên menu"/>
                                </Form.Item>
                                <Form.Item
                                    className={`mb-0`}
                                    label="Đường link">
                                    <Input onChange={e => onChangeName(item, e.target.value, 'slug')}
                                           defaultValue={item.slug} placeholder="Url"/>
                                </Form.Item>
                            </Collapse.Panel>
                        </Collapse>
                    </div>
                    {
                        item.children && item.children.map((child, indexChild) => {
                            return (
                                <ol className="dd-list">
                                    <ItemMenu
                                        onChangeName={onChangeName}
                                        item={child}
                                        key={indexChild}
                                        removeItem={removeItem}/>
                                </ol>
                            )
                        })
                    }
                </li>
            )
        }
        const STATIC_PAGE = [
            {label: 'Trang chủ', id: 'home', value: ''},
            {label: 'Liên hệ', id: 'contact', value: 'lien-he'},
            {label: 'Giỏ hàng', id: 'cart', value: 'gio-hang'},
            {label: 'Đăng kí', id: 'signup', value: 'signup'},
            {label: 'Đăng nhập', id: 'login', value: 'signin'}
        ];
        const App = () => {
            const [items, setItems] = useState([]);
            const [acLoad, setAcLoad] = useState(false);
            const [currentMenu, setMenu] = useState("main");
            const [indexCustom, setIndexCustom] = useState(0);
            const [archive, setArchive] = useState({
                blogs: [],
                products: []
            })
            const getArchive = async () => {
                try {
                    const responseBlog = await Archives.fetch({'per-page': 999, type: 'article'});
                    const responseProduct = await Archives.fetch({'per-page': 999, type: 'product'});
                    const archives = responseBlog.data;
                    const archivesBlog = archives.map(item => {
                        return {label: item.name, slug: item.slug, value: item.id}
                    });
                    const archivesProduct = responseProduct.data;
                    setArchive({
                        blogs: archivesBlog,
                        products: archivesProduct
                    })
                } catch (e) {

                }
            }
            const refInput = useRef({
                staticPage: null
            });
            const [formMenu] = Form.useForm();
            const findItem = (items = [], object) => {
                for (let i = 0; i < items.length; i++) {
                    if (typeof items[i] !== "undefined") {
                        items[i].children = findItem(items[i].children, object);
                    } else if (items[i].id === object.id) {
                        delete items[i];
                    }
                }
                return items;
            }
            const onRemoveItem = (item, event) => {
                setItems(findItem(items, item))
                $(event.target).closest(".dd-item").remove();
            }
            const onChangeName = (item, value, key = 'title') => {
                const itemsList = items.slice();
                const itemIndex = itemsList.findIndex(menu => menu.id === item.id)
                if (itemIndex > -1) {
                    itemsList[itemIndex] = {
                        ...item,
                        [key]: value
                    }
                }
                setItems(itemsList);
            }
            const addMenuItem = (key = 'static-page') => {
                const formValue = formMenu.getFieldValue(key);
                console.log(formValue)
                switch (key) {
                    case 'blog-archive': {
                        const list = items.slice();
                        const blogs = archive.blogs.filter(item => formValue.includes(item.value))
                        blogs && blogs.map((item, index) => {
                            list.push({
                                id: index,
                                key: `archive_blog_${index}`,
                                title: item.label.toUpperCase(),
                                type: 'blog-archive',
                                slug: `/danh-muc/${item.slug}`
                            });
                        });
                        setItems(list);
                    }
                        break;
                    case 'product-archive': {
                        const list = items.slice();
                        const products = archive.products.filter(item => formValue.includes(item.id))
                        console.log("P", archive.products)
                        products && products.map((item, index) => {
                            list.push({
                                id: index,
                                key: `archive_product_${index}`,
                                title: item.name.toUpperCase(),
                                type: 'product-archive',
                                slug: `/danh-muc/${item.slug}`
                            });
                        });
                        setItems(list);
                    }
                        break;
                    case 'static-page': {
                        const list = items.slice();
                        formValue && formValue.map((value, index) => {
                            const page = STATIC_PAGE.find(page => page.value === value);
                            list.push({
                                id: `static_${page.id}`,
                                key: index,
                                title: page.label,
                                type: 'page',
                                slug: `/${value}`
                            });
                        });
                        setItems(list);
                    }
                        break;
                    case 'custom': {
                        const url = formMenu.getFieldValue('custom-url')
                        const name = formMenu.getFieldValue('custom-name')
                        formMenu.validateFields(['custom-url', 'custom-name']).then(values => {
                            if (!values.errorFields) {
                                const item = {
                                    id: `custom_${indexCustom}`,
                                    key: `custom_${indexCustom}`,
                                    title: name,
                                    type: 'custom',
                                    slug: url
                                }
                                items.push(item)
                                setItems([
                                    ...items,
                                ]);
                                setIndexCustom(indexCustom + 1);
                            }
                        })
                    }
                        break;
                    default:
                        break;
                }
                formMenu.resetFields();
            }
            const onSelectMenu = async (e) => {
                setMenu(e);
                await getMenu(e);
            }
            const onSaveMenu = async () => {
                try {
                    let items = JSON.stringify($('#menu-sortable').nestable('serialize'));
                    await Menu.save({
                        items,
                        name: currentMenu,
                        language: 'vi'
                    });
                    await getMenu();
                    message.success("Lưu menu thành công!");
                } catch (e) {
                    message.error(e.message);
                }
            }
            const getMenu = async (menu = currentMenu) => {
                try {
                    const response = await Menu.get(menu);
                    setItems(JSON.parse(response.items));
                } catch (e) {
                    setItems([])
                }
            }

            useEffect(() => {
                getArchive();
                getMenu();
                initSortable(3);

            }, [])
            return (
                <Row gutter={[8, 8]}>
                    <Col sm={8}>
                        <Card title="Thêm menu" extra={
                            <Space>
                                <a>Tạo menu mới</a>
                            </Space>
                        }>
                            <Form
                                form={formMenu}
                                {...{
                                    labelCol: {
                                        sm: 24,
                                        md: 6
                                    },
                                    labelAlign: 'left'
                                }}>
                                <Collapse accordion collapsible="header" defaultActiveKey={['1']}>
                                    <Collapse.Panel header="Trang tĩnh" key="1">
                                        <Form.Item name="static-page">
                                            <Checkbox.Group
                                                name={`static-page`} style=@{{display: 'grid'}} options={STATIC_PAGE}/>
                                        </Form.Item>
                                        <div className="d-flex justify-content-between">
                                            <Button onClick={() => addMenuItem('static-page')} size={"small"}>Add to
                                                menu</Button>
                                        </div>
                                    </Collapse.Panel>
                                    <Collapse.Panel header="Danh mục bài viết" key="3">

                                        <Form.Item
                                            name="blog-archive">
                                            <Select
                                                onChange={e => console.log(e)}
                                                mode={"multiple"} placeholder="Chọn danh mục bài viết">
                                                {archive.blogs && archive.blogs.map((item, index) => {
                                                    return <Select.Option
                                                        object={item}
                                                        key={index}
                                                        value={item.value}>{item.label}</Select.Option>
                                                })}
                                            </Select>
                                        </Form.Item>
                                        <Button onClick={() => addMenuItem('blog-archive')} size={"small"}>
                                            Add to menu</Button>
                                    </Collapse.Panel>
                                    <Collapse.Panel header="Danh mục sản phẩm" key="4">
                                        <Form.Item name={`product-archive`}>
                                            <Select
                                                onChange={e => console.log(e)}
                                                mode={"multiple"} placeholder="Chọn danh mục bài viết">
                                                {archive.products && archive.products.map((item, index) => {
                                                    return <Select.Option
                                                        object={item}
                                                        key={index}
                                                        value={item.id}>{item.name}</Select.Option>
                                                })}
                                            </Select>
                                        </Form.Item>
                                        <Button onClick={() => addMenuItem('product-archive')} size={"small"}>Add to
                                            menu</Button>
                                    </Collapse.Panel>

                                    <Collapse.Panel header="Custom Link" key="6">

                                        <Form.Item rules={[{required: true}]} name="custom-name" label="Tên">
                                            <Input/>
                                        </Form.Item>
                                        <Form.Item rules={[{required: true}]}
                                                   name="custom-url" className="mb-0"
                                                   label="Url">
                                            <Input placeholder="http(s)://"/>
                                        </Form.Item>
                                        <div className="d-flex justify-content-between">
                                            <small className="text-danger">(*) Bắt buộc!</small>
                                            <Button onClick={() => addMenuItem('custom')} size={"small"}>
                                                Add to menu</Button>
                                        </div>
                                    </Collapse.Panel>
                                </Collapse>
                            </Form>
                        </Card>
                    </Col>
                    <Col sm={16}>
                        <Card title="Menu" extra=
                            {
                                <Space>

                                    <div className="d-flex">
                                        <span className="mr-3">Tên menu</span>
                                        <Form.Item label="">
                                            <Select onChange={onSelectMenu} defaultValue={`head`} className={`w-100`}
                                                    placeholder="Chọn vị trí menu">
                                                <Option value={`main`}>Menu main</Option>
                                                <Option value={`footer`}>Menu footer</Option>
                                            </Select>
                                        </Form.Item>
                                        <Button onClick={onSaveMenu} type="primary">Save menu</Button>
                                    </div>
                                </Space>
                            }>
                            <Spin spinning={acLoad}>
                                <Form {...{
                                    labelCol: {
                                        sm: 24,
                                        md: 8
                                    },
                                    labelAlign: 'left'
                                }}>
                                    <div id="menu-sortable" className="custom-dd dd">
                                        <ol className="dd-list">
                                            {items && items.map((item, key) => {
                                                return (<ItemMenu
                                                    onChangeName={onChangeName}
                                                    removeItem={onRemoveItem}
                                                    item={item}
                                                    key={key}/>)
                                            })}
                                        </ol>
                                    </div>
                                </Form>
                            </Spin>
                        </Card>
                    </Col>
                </Row>
            )
        }
    </script>
@stop